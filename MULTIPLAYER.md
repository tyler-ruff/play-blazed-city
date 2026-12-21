# **Blazed City: Backend and multiplayer architecture**

I would approach this by keeping **Blazed City as a static Three.js game on Netlify, while progressively introducing a backend API and real-time multiplayer services.**

You do not need to migrate the game to Next.js, React, or another frontend framework to accomplish this.

Your existing game already has a useful foundation: it has a defined world/map system, player state, vehicles, NPCs, shops, missions, cash, health, weapons, and other gameplay systems. The important next step is separating those systems from the browser's local runtime so that they can eventually interact with persistent accounts and other players.

My recommended architecture is:

Existing frontend

**play.blazed.city**

Static HTML · Three.js · JavaScript

**Firebase Authentication**

User identity, sign-in, ID tokens

**Netlify Functions**

Authenticated API · validation · game operations

**Firebase Firestore**

Accounts, profiles, saved games, inventory, progression

**Ably**

Live player positions, presence, chat, lobbies, events

**Multiplayer game sessions**

Shared world state and player synchronization

I would use Firebase for identity and persistence, Netlify for your application backend, and Ably for real-time communication.

There is no need to use Firebase Realtime Database and Ably for the same real-time responsibilities.

## **1. Give each service a specific responsibility**

I would divide the system as follows:

| Service                | Responsibility                                            |
| ---------------------- | --------------------------------------------------------- |
| Firebase Auth          | Registration, login, password reset, identity             |
| Firestore              | Profiles, saved games, inventory, properties, progression |
| Netlify Functions      | API, authorization, game operations, lobby management     |
| Ably                   | Multiplayer communication, presence, chat, events         |
| Three.js               | Rendering, camera, controls, local physics                |
| Game session authority | Validating shared gameplay and preventing cheating        |

### **Firebase Authentication**

Use Firebase Authentication as the single identity provider.

The browser obtains the user's Firebase ID token:

```
const user = auth.currentUser;
const idToken = await user.getIdToken();

const response = await fetch("/api/profile", {
  headers: {
    Authorization: `Bearer ${idToken}`
  }
});
```

Every protected Netlify Function verifies that token using Firebase Admin SDK.

```
const decoded = await admin
  .auth()
  .verifyIdToken(idToken);

const uid = decoded.uid;
```

Do not accept a UID supplied in the request body as proof of identity. Always derive it from the verified token.

Firebase documents this exact client-to-custom-backend authentication pattern.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://firebase.google.com\&sz=32)

Firebase+1



### **Firestore**

Use Firestore for information that should survive a browser session.

For example:

```
users/
  {uid}/
    profile
    statistics
    settings

    saves/
      {saveId}

    inventory/
      {itemId}

    properties/
      {propertyId}

    vehicles/
      {vehicleId}
```

I would also create a separate collection for world-level data:

```
worlds/
  blazed-city/
    metadata
    districts/
    businesses/
    properties/
    economy/
```

This becomes particularly important once Blazed City includes user-owned real estate, businesses, equipment, and goods.

**An important distinction:** Do not save the entire Three.js scene. Save the underlying game data that can reconstruct the scene.

For example:

```
{
  "version": 1,
  "mapId": "town",
  "player": {
    "position": {
      "x": 120,
      "y": 0,
      "z": 85
    },
    "rotation": 1.25,
    "health": 100,
    "armor": 50,
    "cash": 1500,
    "weapon": "pistol",
    "ownedWeapons": ["fists", "pistol", "smg"]
  },
  "progression": {
    "knockouts": 12,
    "completedMissions": []
  }
}
```

This is illustrative rather than an exact serialization of your current game.

Your existing `P` object contains much of the player state already, including position, health, armor, cash, weapons, and vehicle information. That makes it a natural starting point for a dedicated player-state model.

One change I would make before saving games: introduce a stable map seed. Your map generation currently uses randomness for buildings, vehicles, props, and other world elements. A seed will make it easier to reconstruct the same environment when loading a saved game.

## **2. Netlify Functions: build an actual API**

I would establish `/api/` as the backend interface, even though the site remains static.

For example:

| Endpoint                 | Method | Purpose             |
| ------------------------ | ------ | ------------------- |
| `/api/profile`           | GET    | Get current profile |
| `/api/profile`           | PATCH  | Update profile      |
| `/api/saves`             | GET    | List saved games    |
| `/api/saves`             | POST   | Create save         |
| `/api/saves/:id`         | GET    | Load save           |
| `/api/saves/:id`         | PUT    | Update save         |
| `/api/lobbies`           | GET    | Browse lobbies      |
| `/api/lobbies`           | POST   | Create lobby        |
| `/api/lobbies/:id/join`  | POST   | Join lobby          |
| `/api/lobbies/:id/leave` | POST   | Leave lobby         |
| `/api/realtime/token`    | GET    | Issue Ably token    |

Netlify supports routing functions to custom paths, so these can be clean API endpoints rather than exposing the default `/.netlify/functions/` paths.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.netlify.com\&sz=32)

Netlify Docs+1



### **Suggested project structure**

You can retain the existing HTML file and gradually move JavaScript into modules.

```
blazed-city/
│
├── index.html
├── netlify.toml
├── package.json
│
├── public/
│   ├── assets/
│   └── models/
│
├── src/
│   ├── main.js
│   │
│   ├── game/
│   │   ├── engine.js
│   │   ├── world.js
│   │   ├── player.js
│   │   ├── vehicles.js
│   │   ├── missions.js
│   │   ├── economy.js
│   │   └── state.js
│   │
│   ├── auth/
│   │   ├── firebase.js
│   │   ├── session.js
│   │   └── account-ui.js
│   │
│   ├── persistence/
│   │   ├── save-manager.js
│   │   └── load-manager.js
│   │
│   ├── multiplayer/
│   │   ├── ably.js
│   │   ├── lobby.js
│   │   ├── presence.js
│   │   ├── players.js
│   │   └── synchronization.js
│   │
│   └── api/
│       └── client.js
│
├── netlify/
│   └── functions/
│       ├── profile.mjs
│       ├── saves.mjs
│       ├── lobbies.mjs
│       ├── lobby-join.mjs
│       ├── lobby-leave.mjs
│       └── realtime-token.mjs
│
└── shared/
    ├── schemas/
    │   ├── player.js
    │   ├── lobby.js
    │   └── save.js
    └── constants/
```

You don't have to restructure everything at once. Start by extracting `P`, save/load functionality, and the API client.

### **Environment variables**

Configure these in Netlify's environment variable settings, not in your public HTML or JavaScript:

```
FIREBASE_PROJECT_ID
FIREBASE_CLIENT_EMAIL
FIREBASE_PRIVATE_KEY

ABLY_API_KEY
```

These are server-side credentials. Your Firebase web configuration is not a substitute for securing your backend.

Netlify Functions can access appropriately scoped environment variables at runtime.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.netlify.com\&sz=32)

Netlify Docs



## **3. Ably versus Firebase Realtime Database**

This is probably the most important architectural decision.

Both can support multiplayer, but they have different strengths.

[Ably announces $70 million Series B funding from Insight Partners and Dawn Capital](https://images.openai.com/static-rsc-4/gcxXuKjfoYuqndFWvoR8S6JPcGrxC8hMK-MROldoL-5sibEc3iYHDkkUg_rdVxPiowbVcI94_QbMkuc3a-pZL7mnFGN4C4BiaNdHEL2yaPNEWrvImTEtncyptzzL82LXj64DxWStHS2EcoPW1znTsjBMTBpKTDeF_o3ZPrKXqAQ?purpose=inline)

**Option A: Ably**

My preference

Ably handles real-time communication between players.

- Player presence and connection status.
- Real-time position updates.
- Lobby membership events.
- Chat.
- Vehicle and world events.
- Reconnection and message recovery.

Its channel-based architecture is particularly useful for multiplayer games.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://ably.com\&sz=32)

Presence+1



[Firebase Realtime Database Supports SSL Certificate Transparency](https://images.openai.com/static-rsc-4/JOLpM-0QGupa0Jzwol9DAxZ5gWsZXSfqQL-orbMLeK-rtm-NKH98OcDAI5yD_2WRdQ4Hr2Q6di9IWgQSvoNI5Ll5c0guOi088J5EGRgv_JB5ftU9qiMQZwujALM6LnkfZoO_5WfEyy6tjT4u3l6FcFuZ2wynUveyurGIcyeRUFU?purpose=inline)

**Option B: Firebase Realtime Database**

Firebase RTDB can handle both live data synchronization and presence.

- Player position data.
- Active player lists.
- Lobby state.
- Real-time chat.
- Connection status using `onDisconnect()`.

Its JSON-based data synchronization model makes it straightforward to integrate with your existing Firebase authentication.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://firebase.google.com\&sz=32)

Firebase



### **My recommendation: Firebase + Ably**

I would not use both as competing real-time databases.

Instead:

| Data                      | Storage       |
| ------------------------- | ------------- |
| User authentication       | Firebase Auth |
| User profiles             | Firestore     |
| Saved games               | Firestore     |
| Player inventory          | Firestore     |
| Properties and businesses | Firestore     |
| Lobby directory           | Firestore     |
| Active lobby presence     | Ably          |
| Live player positions     | Ably          |
| Live player actions       | Ably          |
| Multiplayer chat          | Ably          |

This gives you a fairly clean separation.

You also avoid constantly writing player coordinates into Firestore, which would be unnecessary for rapidly changing gameplay state.

### **How Ably authentication should work**

The browser must never receive your permanent Ably API key.

Instead:

1. User signs into Firebase.
2. Browser requests `/api/realtime/token`.
3. Netlify verifies the Firebase ID token.
4. Netlify determines which lobby the user is permitted to access.
5. Netlify issues a short-lived Ably token with restricted channel capabilities.
6. Browser connects to Ably using that token.

For example, a user in lobby `abc123` might receive permissions for:

```
{
  "game:lobby:abc123": [
    "publish",
    "subscribe",
    "presence"
  ]
}
```

In practice, you should issue the narrowest possible permissions. You might also separate chat from gameplay channels.

Ably supports token authentication and channel-specific capabilities, including short-lived JWTs suited to serverless backends.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://ably.com\&sz=32)

Token auth+1



## **4. How I would structure multiplayer lobbies**

I would build multiplayer around the concept of a game session.

A lobby is not necessarily the entire city. It is a session in which a group of players shares a particular world instance.

For example:

**Blazed City Multiplayer**

Example

# **3/8**

Players online

# **Public**

Lobby visibility

**Players**

Host

Tyler

Online

Marcus

Online

Sarah

Online

**Session settings**

- Map: Blazed City
- Maximum players: 8
- Game mode: Free Roam
- Private: No
- Voice chat: Future feature

### **Firestore lobby structure**

```
lobbies/
  {lobbyId}/
    name
    hostUid
    mapId
    visibility
    maxPlayers
    status
    gameMode
    createdAt

    members/
      {uid}/
        displayName
        role
        joinedAt
```

I would also keep a separate player profile collection rather than duplicating account information unnecessarily.

### **Ably channel structure**

For each lobby:

```
game:lobby:{lobbyId}
game:lobby:{lobbyId}:chat
game:lobby:{lobbyId}:events
```

The first channel handles player synchronization, the second chat, and the third gameplay events.

For example, the player synchronization channel might publish:

```
{
  type: "player:update",
  playerId: "firebase-uid",
  position: {
    x: 120,
    y: 0,
    z: 85
  },
  rotation: 1.25,
  animation: "walking",
  timestamp: Date.now()
}
```

Other players subscribe and update their corresponding character models in Three.js.

**Important:** Do not broadcast the entire game state every frame. Send compact updates at a controlled frequency, perhaps 10–20 times per second initially, and interpolate remote player positions between updates.

For example, if another player sends a position update, you should smoothly move their rendered character toward that position rather than teleporting them.

Ably presence can also automatically track who is connected to a lobby.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://ably.com\&sz=32)

Presence+1



## **5. The important distinction: networking versus game authority**

There is one architectural issue I would address before implementing multiplayer.

**Ably is a communication service, not a game server.**

Likewise, Netlify Functions are request-based serverless functions. They do not maintain a continuously running game simulation or a permanent WebSocket connection. Netlify now has a separate Server product for long-lived connections and stateful server applications.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.netlify.com\&sz=32)

Netlify Docs+1



You have two possible multiplayer approaches.

### **Approach A: Client-authoritative multiplayer**

One player acts as the session host.

- The host runs the game simulation.
- Other players send their inputs.
- The host publishes authoritative updates.
- Everyone renders the same shared world.

This is relatively straightforward for an initial prototype.

However, the host can cheat, disconnecting the host can disrupt the session, and you need to validate important actions.

### **Approach B: Server-authoritative multiplayer**

A dedicated game server manages the actual simulation.

- Players send movement and action inputs.
- The server calculates player positions.
- The server manages collisions.
- The server validates combat.
- The server manages vehicles.
- The server processes transactions.
- The server broadcasts resulting state.

Clients become renderers and input devices rather than authorities.

This is considerably more appropriate for a persistent, economy-driven multiplayer game.

### **My proposed progression**

1. **Stage 1 — Single-player with accounts**

   Firebase authentication, profile management, save/load functionality.
2. **Stage 2 — Basic multiplayer**

   Ably channels, lobby creation, player presence, player movement, and chat.
3. **Stage 3 — Shared gameplay**

   Shared vehicles, synchronized interactions, combat, NPCs, and missions.
4. **Stage 4 — Dedicated game authority**

   Introduce a persistent Node.js game server or equivalent. Move important simulation and transaction validation server-side.
5. **Stage 5 — Persistent multiplayer world**

   Shared property ownership, businesses, economy, goods, player trading, and world events.

You can keep Ably throughout these stages. It can continue to handle communication even after you introduce a dedicated game server.

For an early prototype, I would not build the entire authoritative server immediately. I would, however, design the interfaces so that you can replace client-authoritative simulation later without rewriting the entire game.

## **6. Saving games and preventing data problems**

I would implement a save manager independent of the game engine.

For example:

```
// persistence/save-manager.js

export async function saveGame() {
  const state = serializePlayerState();

  const response = await fetch("/api/saves/autosave", {
    method: "PUT",
    headers: {
      "Content-Type": "application/json",
      Authorization: `Bearer ${await auth.currentUser.getIdToken()}`
    },
    body: JSON.stringify(state)
  });

  if (!response.ok) {
    throw new Error("Unable to save game");
  }

  return response.json();
}
```

The server should:

1. Verify the Firebase identity.
2. Validate the submitted save structure.
3. Check that the player owns the save.
4. Validate values such as cash, health, inventory, and position.
5. Update Firestore.
6. Return the updated save version.

I would support:

- Manual saves.
- Automatic saves every few minutes.
- Saving when exiting a session.
- Multiple save slots.
- Save versioning.
- Recovery from failed saves.

One particularly important consideration: **Never trust client-submitted economic transactions.**

For example, purchasing a vehicle should eventually be a server-side transaction that checks the player's balance, deducts the money, and grants the vehicle atomically.

Firestore transactions are useful for this.

## **7. Shared world versus individual saves**

As Blazed City develops, I would distinguish between three types of data.

| Data category     | Examples                                         | Persistence        |
| ----------------- | ------------------------------------------------ | ------------------ |
| Personal          | Health, cash, inventory, owned vehicles          | Firestore          |
| Shared persistent | Properties, businesses, world economy            | Firestore          |
| Session transient | Player position, active combat, current activity | Ably / game server |

This distinction becomes important when you introduce the real-estate and business systems.

For example, suppose Player A purchases a commercial property.

That purchase should update the persistent world database, not simply Player A's local save.

When Player B joins the city, they should see that same property as owned.

Likewise, if someone purchases goods from a business, the inventory and financial transactions should be processed against shared world data.

I would eventually introduce a world identifier:

```
worlds/
  blazed-city/
    properties/
    businesses/
    inventories/
    transactions/
    events/
```

This also leaves room for multiple independently hosted city instances in the future.

## **8. A few things I would change in the existing game now**

Looking at your uploaded HTML, the current implementation is still largely a single-file game. It has a global `P` player object, global vehicle and pedestrian collections, a `load()` function that rebuilds the world, and a central animation/update loop.&#x20;

Blazed City.html

Blazed City.html



I would gradually introduce these abstractions:

**PlayerState**

Responsible for:

- Position and rotation.
- Health and armor.
- Cash and inventory.
- Weapons.
- Owned vehicles.
- Progression.

**WorldState**

Responsible for:

- Map identifier and seed.
- World objects.
- Businesses.
- Properties.
- Shared economy.
- Persistent changes.

**SessionState**

Responsible for:

- Lobby identifier.
- Connected players.
- Current game mode.
- Session host or server.
- Active multiplayer events.

**NetworkManager**

Responsible for:

- Ably connections.
- Channel subscriptions.
- Presence.
- Sending and receiving player updates.
- Reconnection.

**SaveManager**

Responsible for:

- Serialization.
- Deserialization.
- Save versions.
- Autosaving.
- Restoring player state.

This is the separation that will allow you to add multiplayer without having to redesign the rendering engine.

## **9. My recommended initial implementation**

I would start with a relatively small backend milestone rather than immediately implementing multiplayer.

**Milestone 1 — Account and persistence foundation**

Recommended starting point

0 of 10 completed

0%

Extract the existing JavaScript into separate modules without changing gameplay.

Install and configure Firebase Authentication.

Create a login and registration interface.

Create Firestore user profiles.

Implement PlayerState and WorldState.

Implement SaveManager and LoadManager.

Create authenticated Netlify Functions.

Add manual save slots and autosaving.

Add a logout and account menu.

Test saving and restoring the game across different browsers.

After that, I would introduce Ably and build the lobby system.

### **A note about scaling**

For your initial deployment, Netlify Functions should be sufficient for account management, saves, lobby creation, and token issuance. Standard synchronous functions currently have a 60-second execution limit and do not maintain connections between requests.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.netlify.com\&sz=32)

Netlify Docs+1



For the eventual persistent simulation, I would evaluate either:

- Netlify Server with a long-lived Node.js game process.
- A dedicated Node.js server hosted on a VPS.
- Cloudflare Durable Objects for individually coordinated game sessions.

Given your existing infrastructure experience with Firebase and Cloudflare, the latter is also worth considering. Each lobby could eventually have its own authoritative game-session coordinator.

## **Final architectural recommendation**

## **Blazed City technology stack**

**Frontend:** HTML, JavaScript, Three.js

**Hosting:** Netlify

**Authentication:** Firebase Auth

**Database:** Cloud Firestore

**Real-time:** Ably

**Backend API:** Netlify Functions

**Future game server:** Node.js / Cloudflare Durable Objects

**One additional design decision:** I would make the game capable of running in three modes: `singleplayer`, `multiplayer`, and eventually `persistent-world`. That way, the same rendering and gameplay systems can operate with different state providers and networking configurations.

The most useful next step would be to restructure your existing uploaded HTML into a modular project while preserving the current game exactly, then establish Firebase authentication and the first Netlify API endpoints. That gives you a foundation for every subsequent feature without prematurely rebuilding the game engine.