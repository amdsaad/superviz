# Comprehensive Report: Self-Hosting SuperViz with Matterport & Video Integration

**Report Generated**: 2025-11-11
**Repository**: SuperViz Monorepo
**Author**: Deep Codebase Analysis

---

## Executive Summary

**Critical Finding**: SuperViz is a **client-side SDK library**, not a complete application. The current codebase **does NOT include backend services**. To self-host SuperViz, you will need to:

1. **Build and host 4 backend services** (currently hosted by SuperViz)
2. **Deploy the client SDK** to your applications
3. **Configure Matterport integration** with proper API keys
4. **Set up video conferencing infrastructure** with WebRTC

**Complexity Level**: High - Requires significant backend development

---

## 1. Architecture Overview

### Current SuperViz Architecture

```
┌────────────────────────────────────────────────────────────┐
│                    Your Web Application                     │
│              (Client-side JavaScript/TypeScript)             │
└───────────────────────┬────────────────────────────────────┘
                        │
        ┌───────────────┴──────────────┐
        │   SuperViz SDK (Client)      │
        │   @superviz/sdk              │
        │   - Comments                 │
        │   - Presence (Mouse Pointers)│
        │   - Video Conference         │
        │   - Real-time Data           │
        └───────┬──────────────────────┘
                │
    ┌───────────┼───────────┬─────────────────┐
    │           │           │                 │
    ▼           ▼           ▼                 ▼
┌──────┐  ┌──────────┐ ┌─────────┐  ┌────────────────┐
│ REST │  │Socket.IO │ │  CDN    │  │ Video Service  │
│ API  │  │ Server   │ │         │  │   (iframe)     │
└──────┘  └──────────┘ └─────────┘  └────────────────┘
  :443       :443         :443           :443

Required Backend Services (NOT in this repo):
1. api.superviz.com          - REST API
2. io.superviz.com           - Socket.IO (WebSocket)
3. production.cdn.superviz.com - Static Assets
4. video-frame.superviz.com  - Video Conference Layer
```

---

## 2. Required Backend Services

### Service 1: REST API Server

**Current Production URL**: `https://api.superviz.com`
**Technology**: Node.js/Express (assumed)
**Location**: `/home/user/superviz/packages/sdk/src/services/api/index.ts`

**Required Endpoints**:

| Endpoint | Method | Purpose | Request Body |
|----------|--------|---------|--------------|
| `/user/checkapikey` | POST | Validate API key | `{ apiKey: string }` |
| `/immersive-config` | POST | Fetch SDK configuration | `{ apiKey: string }` |
| `/user/check_limits_v2` | GET | Check component limits | Headers: `{ apikey }` |
| `/user/watermark` | POST | Fetch watermark settings | `{ apiKey: string }` |
| `/annotations` | POST | Create annotation/pin | `{ roomId, groupId, userId, position, ... }` |
| `/annotations` | GET | Fetch annotations | Query: `?roomId=...` |
| `/annotations/resolve/{id}` | POST | Resolve annotation | `{}` |
| `/annotations/{id}` | DELETE | Delete annotation | `{}` |
| `/comments` | POST | Create comment | `{ annotationId, userId, text, mentions }` |
| `/comments/{id}` | PUT | Update comment | `{ text }` |
| `/comments/{id}` | DELETE | Delete comment | `{}` |
| `/participants` | POST | Create participant | `{ id, name, email, avatar }` |
| `/participants/{id}` | GET | Fetch participant | - |
| `/groups/participants/{groupId}` | GET | Fetch group participants | Query: `?take=10000` |
| `/mentions` | POST | Create mention | `{ commentId, mentionedId, ... }` |
| `/activity` | POST | Log user activity | `{ userId, groupId, groupName, meetingId, product }` |

**Database Requirements**:
- Users/API Keys table
- Annotations table
- Comments table
- Participants table
- Groups table
- Mentions table
- Activity logs table
- Component limits/quotas table

**Sample Response Formats**:

```typescript
// /user/checkapikey response
{
  "success": true,
  "userId": "string",
  "limits": {
    "maxParticipants": 50,
    "features": ["comments", "video", "presence"]
  }
}

// /immersive-config response
{
  "features": {
    "comments": true,
    "video": true,
    "presence": true
  },
  "customization": {
    "colors": {},
    "branding": {}
  }
}

// /user/check_limits_v2 response
{
  "limits": {
    "presence": 200,
    "video": 16,
    "realtime": 200,
    "comments": 200,
    "whoIsOnline": 200
  }
}
```

### Service 2: Socket.IO Server (Real-time WebSocket)

**Current Production URL**: `https://io.superviz.com`
**Technology**: Socket.IO v4.7.5+ (Node.js)
**Location**: `/home/user/superviz/packages/socket-client/`

**Connection Setup**:
```typescript
// Client connects with:
const manager = new Manager('https://io.superviz.com', {
  reconnection: true,
  reconnectionDelay: 1000,
  reconnectionDelayMax: 5000,
  reconnectionAttempts: 5,
  extraHeaders: {
    'sv-api-key': apiKey
  }
});

const socket = manager.socket(`/${environment}`, {
  auth: {
    apiKey: apiKey,
    origin: window.location.origin,
    environment: 'prod' | 'dev'
  }
});
```

**Required Socket.IO Events**:

**Server → Client Events**:
```typescript
// Connection events
'connect'
'disconnect'
'connect_error'
'error'
'reconnect'
'reconnect_attempt'
'reconnect_error'
'reconnect_failed'

// Presence events
'presence.joined-room'      // New participant joined
'presence.leave'            // Participant left
'presence.update'           // Participant data updated
'presence.get'              // Response with all participants

// Custom room events
'room.{eventName}'          // Custom events emitted via room.emit()
```

**Client → Server Events**:
```typescript
// Presence management
'presence.get'              // Request all participants in room
'presence.update'           // Update participant presence data

// Room management
'room.join'                 // Join a room
'room.leave'                // Leave a room
'room.emit'                 // Broadcast custom event to room
'room.history'              // Get room event history

// Video-specific events
'meeting.kick-participant'
'realtime.gather'
'realtime.follow-participant'
'realtime.go-to-participant'
'realtime.drawing-change'
```

**Event Payload Formats**:
```typescript
// presence.joined-room
{
  connectionId: string,
  data: {
    id: string,
    name: string,
    email: string,
    avatar: { imageUrl: string, model3DUrl: string },
    type: 'host' | 'guest' | 'audience',
    slot: {
      index: number,
      color: string,
      textColor: string,
      colorName: string,
      timestamp: number
    },
    activeComponents: string[]
  },
  id: string,
  name: string,
  timestamp: number
}

// presence.update
{
  roomId: string,
  connectionId: string,
  data: { /* any custom data */ },
  id: string,
  name: string,
  timestamp: number
}
```

**Backend Requirements**:
- Real-time participant tracking per room
- Room-based message broadcasting
- Presence state management
- Connection persistence & reconnection handling
- Room history storage (optional, for late joiners)
- Participant slot assignment (color codes)

### Service 3: CDN (Static Assets)

**Current Production URL**: `https://production.cdn.superviz.com`
**Technology**: AWS S3 + CloudFront or similar

**Required Assets**:
```
/static/pin-html.png                    # Comment pin icon
/static/mouse-pointers/{color}.svg      # Presence indicators (multiple colors)
/static/superviz-gray-logo.svg          # Watermark logo
/static/default-avatars/*.png           # User avatar defaults
```

**Setup**: Any CDN or static file server with CORS enabled

### Service 4: Video Conference Service

**Current Production URL**: `https://video-frame.superviz.com`
**Technology**: WebRTC + Custom video UI (React/vanilla JS)
**Architecture**: Embedded iframe application

**This is the MOST COMPLEX service** - Requires:

1. **WebRTC Infrastructure**:
   - TURN servers (for NAT traversal)
   - STUN servers (for peer discovery)
   - Media server (e.g., Janus, mediasoup, Jitsi)
   - Signaling server (WebSocket-based)

2. **Video Conference UI** (iframe application):
   - Camera/microphone controls
   - Screen sharing
   - Participant grid/list view
   - Chat interface
   - Recording functionality
   - Meeting settings

3. **Communication Bridge**:
   - postMessage API for iframe ↔ host communication
   - Sync with Socket.IO server for participant data

**Example TURN/STUN Configuration**:
```javascript
// WebRTC peer connection config
{
  iceServers: [
    { urls: 'stun:stun.l.google.com:19302' },
    {
      urls: 'turn:your-turn-server.com:3478',
      username: 'user',
      credential: 'password'
    }
  ]
}
```

**Open Source Alternatives**:
- **Jitsi Meet** (full video conferencing solution)
- **mediasoup** (SFU media server)
- **Janus Gateway** (WebRTC server)
- **LiveKit** (modern WebRTC infrastructure)

### Service 5: Remote Configuration Service

**Current Production URL**: `https://remote-config.superviz.com`
**Purpose**: Version-based configuration delivery
**Technology**: Simple REST API or static file server

**Endpoints**:
```
GET /sdk/{version}?env={environment}
GET /video/{version}?env={environment}
GET /features/{apiKey}
```

**Sample Response**:
```json
{
  "apiUrl": "https://your-api-server.com",
  "conferenceLayerUrl": "https://your-video-service.com/index.html"
}
```

---

## 3. Matterport Integration Guide

### Prerequisites

1. **Matterport SDK Key**: Obtain from [Matterport Developer Portal](https://matterport.com/developers)
2. **Matterport Model ID**: Your 3D space identifier (e.g., `Zh14WDtkjdC`)
3. **SuperViz Room Setup**: Working SuperViz backend services

### Integration Steps

#### Step 1: Install Required Packages

```bash
npm install @superviz/room @superviz/matterport-plugin
```

#### Step 2: Set Up Matterport Iframe

```html
<!DOCTYPE html>
<html>
<head>
  <title>Matterport + SuperViz</title>
</head>
<body>
  <iframe
    id="matterport-container"
    src="/mp-bundle/showcase.html?applicationKey=YOUR_MATTERPORT_KEY&m=MODEL_ID"
    style="width: 100%; height: 100vh; border: none;"
    allow="camera *; microphone *; display-capture *;"
  ></iframe>

  <script src="app.js"></script>
</body>
</html>
```

#### Step 3: Initialize SuperViz + Matterport

**File**: `app.js` (Example from `/home/user/superviz/apps/playground/src/pages/matterport.tsx`)

```javascript
import { Room } from '@superviz/room';
import { Presence3D, MatterportPin } from '@superviz/matterport-plugin';
import { Comments } from '@superviz/sdk';

// Configuration
const SUPERVIZ_API_KEY = 'your-api-key';
const SUPERVIZ_ROOM_ID = 'my-matterport-room';
const MATTERPORT_KEY = 'your-matterport-key';
const MATTERPORT_MODEL_ID = 'Zh14WDtkjdC';

// Wait for iframe to load
const showcase = document.getElementById('matterport-container');

showcase.addEventListener('load', async () => {
  try {
    // Step 1: Connect to Matterport SDK
    const showcaseWindow = showcase.contentWindow;
    const mpSdk = await showcaseWindow.MP_SDK.connect(
      showcaseWindow,
      MATTERPORT_KEY
    );

    console.log('Matterport SDK connected');

    // Step 2: Initialize SuperViz Room
    const room = await Room(SUPERVIZ_API_KEY, {
      roomId: SUPERVIZ_ROOM_ID,
      participant: {
        id: generateUUID(), // Your user ID generation
        name: 'John Doe',
        email: 'john@example.com'
      },
      group: {
        id: 'your-organization-id',
        name: 'Your Organization'
      },
      environment: 'prod', // or 'dev'
      debug: true
    });

    console.log('SuperViz Room created');

    // Step 3: Create Presence3D Component (Avatars + Laser Pointers)
    const matterportPresence = new Presence3D(mpSdk, {
      isAvatarsEnabled: true,
      isLaserEnabled: true,
      isNameEnabled: true,
      avatarConfig: {
        height: 0.25,           // Vertical offset
        scale: 0.55,            // Avatar size
        laserOrigin: { x: 0, y: -0.2, z: 0.07 }  // Laser start point
      }
    });

    // Step 4: Add Presence to Room
    room.addComponent(matterportPresence);

    // Step 5: (Optional) Add Comments/Annotations
    const pinAdapter = new MatterportPin(mpSdk, showcase);
    const comments = new Comments(pinAdapter, {
      buttonLocation: 'container'
    });

    room.addComponent(comments);

    console.log('Matterport collaboration initialized!');

    // Step 6: (Optional) Add collaboration controls
    setupCollaborationControls(matterportPresence);

  } catch (error) {
    console.error('Initialization failed:', error);
  }
});

// Helper function for collaboration controls
function setupCollaborationControls(presence) {
  // Follow a participant
  document.getElementById('follow-btn').addEventListener('click', () => {
    const participantId = getSelectedParticipant();
    presence.follow(participantId);
  });

  // Gather all to your location
  document.getElementById('gather-btn').addEventListener('click', () => {
    presence.gather();
  });

  // Go to participant's location
  document.getElementById('goto-btn').addEventListener('click', () => {
    const participantId = getSelectedParticipant();
    presence.goTo(participantId);
  });
}

function generateUUID() {
  return 'xxxxxxxx-xxxx-4xxx-yxxx-xxxxxxxxxxxx'.replace(/[xy]/g, function(c) {
    const r = Math.random() * 16 | 0;
    const v = c === 'x' ? r : (r & 0x3 | 0x8);
    return v.toString(16);
  });
}
```

### Matterport Features Available

**1. 3D Avatars**
- Location: `/home/user/superviz/packages/matterport/src/components/AvatarLerper.ts`
- Default avatar: Ready Player Me GLB model
- Custom avatars: Set `avatarConfig.model3DUrl` to your GLB file
- Circular positioning around sweep center

**2. Laser Pointers**
- Location: `/home/user/superviz/packages/matterport/src/components/LaserPointer.ts`
- Real-time cursor tracking in 3D
- Color-coded by participant
- Configurable origin point

**3. Name Tags**
- Location: `/home/user/superviz/packages/matterport/src/components/AvatarName.ts`
- Displayed above avatars
- Color-coded backgrounds
- Auto-scaling based on avatar height

**4. Camera Synchronization**
```javascript
// Follow mode - all participants follow one person
matterportPresence.follow(participantId);

// Gather mode - bring everyone to your location
matterportPresence.gather();

// Go to participant - navigate to specific participant
matterportPresence.goTo(participantId);
```

**5. 3D Comments/Pins**
- Pin comments at exact 3D locations
- Camera pose storage for reproduction
- Visibility culling (hides pins behind objects)
- Works across all Matterport modes (Inside, Dollhouse, Floorplan)

**Matterport Events**:
```javascript
// Subscribe to participant events
room.on('participant-joined', (participant) => {
  console.log('New participant:', participant.data);
});

room.on('participant-left', (participant) => {
  console.log('Participant left:', participant.id);
});

room.presence.on('presence.update', (participant) => {
  console.log('Participant updated:', participant.data);
});
```

---

## 4. Video Meeting Integration Guide

### Prerequisites

1. **Video Conference Service**: Self-hosted or use existing solution
2. **WebRTC Infrastructure**: TURN/STUN servers
3. **SuperViz Backend**: All 4 backend services running

### Integration Steps

#### Option A: Using SuperViz Video Package

```bash
npm install @superviz/room @superviz/video
```

```javascript
import { Room } from '@superviz/room';
import { VideoConference } from '@superviz/video';

const room = await Room(SUPERVIZ_API_KEY, {
  roomId: 'video-meeting-room',
  participant: {
    id: 'user-123',
    name: 'John Doe',
    email: 'john@example.com'
  },
  group: {
    id: 'org-id',
    name: 'Organization Name'
  },
  environment: 'prod'
});

const videoConference = new VideoConference({
  participantType: 'host', // 'host', 'guest', or 'audience'
  permissions: {
    toggleMic: true,
    toggleCamera: true,
    toggleScreenShare: true,
    toggleRecording: false,
    toggleChat: true,
    toggleParticipantList: true
  },
  brand: {
    logoUrl: 'https://your-logo.png',
    styles: 'custom-css-string'
  },
  i18n: {
    language: 'en',
    locales: [
      {
        language: 'en',
        messages: {
          'meeting.join': 'Join Meeting',
          'meeting.leave': 'Leave Meeting'
        }
      }
    ]
  }
});

room.addComponent(videoConference);

// Subscribe to video events
videoConference.subscribe('my.participant.joined', (participant) => {
  console.log('I joined the meeting:', participant);
});

videoConference.subscribe('participant.list.update', (participants) => {
  console.log('Participants:', participants);
});

videoConference.subscribe('host.changed', (hostId) => {
  console.log('New host:', hostId);
});
```

#### Option B: Using SuperViz SDK (Full Featured)

```bash
npm install @superviz/sdk
```

```javascript
import SuperVizRoom from '@superviz/sdk';

const superviz = await SuperVizRoom(SUPERVIZ_API_KEY, {
  roomId: 'meeting-room',
  participant: {
    id: 'user-123',
    name: 'John Doe',
  },
  group: {
    id: 'org-id',
    name: 'Organization'
  }
});

const video = superviz.addComponent('videoConference', {
  participantType: 'host',
  defaultAvatars: true,
  enableFollow: true,
  enableGather: true,
  enableGoTo: true,
  layoutMode: 'grid',
  layoutPosition: 'right',
  camerasPosition: 'left'
});
```

### Video Configuration Options

**Full Configuration Reference** (`/home/user/superviz/packages/video/src/services/video-manager/types.ts`):

```typescript
interface VideoConferenceProps {
  // Participant role
  participantType?: 'host' | 'guest' | 'audience';

  // Feature permissions
  permissions?: {
    toggleMic?: boolean;              // Can toggle microphone
    toggleCamera?: boolean;           // Can toggle camera
    toggleScreenShare?: boolean;      // Can share screen
    toggleRecording?: boolean;        // Can record (host only)
    toggleChat?: boolean;             // Can use chat
    toggleParticipantList?: boolean;  // Can see participant list
    allowGuests?: boolean;            // Allow guests without host
  };

  // Layout configuration
  layoutMode?: 'grid' | 'list';                    // Video tile layout
  layoutPosition?: 'left' | 'right' | 'center';    // UI position
  camerasPosition?: 'left' | 'right' | 'top' | 'bottom';  // Camera tiles

  // Devices
  devices?: {
    audioInput: boolean;      // Microphone
    audioOutput: boolean;     // Speakers
    videoInput: boolean;      // Camera
  };

  // Collaboration features
  enableFollow?: boolean;     // Follow participant's view
  enableGather?: boolean;     // Gather all to host
  enableGoTo?: boolean;       // Go to participant

  // UI customization
  brand?: {
    logoUrl?: string;         // Custom logo
    styles?: string;          // Custom CSS
  };

  // Localization
  i18n?: {
    language?: string;
    locales?: Locale[];
  };

  // Other
  skipMeetingSettings?: boolean;   // Skip pre-join settings screen
  defaultAvatars?: boolean;        // Use default avatars
  waterMark?: boolean;             // Show watermark
  offset?: {                       // Frame positioning
    top?: number;
    bottom?: number;
    left?: number;
    right?: number;
  };
}
```

### Video Events

```javascript
import { VideoEvent } from '@superviz/video';

// Host changed
videoConference.subscribe(VideoEvent.HOST_CHANGED, (hostId) => {
  console.log('New host:', hostId);
});

// Participant joined
videoConference.subscribe(VideoEvent.MY_PARTICIPANT_JOINED, (participant) => {
  console.log('I joined:', participant);
});

// Participant left
videoConference.subscribe(VideoEvent.MY_PARTICIPANT_LEFT, () => {
  console.log('I left the meeting');
});

// Kicked from meeting
videoConference.subscribe(VideoEvent.MY_PARTICIPANT_KICKED, () => {
  alert('You have been removed from the meeting');
});

// Participant list updated
videoConference.subscribe(VideoEvent.PARTICIPANT_LIST_UPDATE, (participants) => {
  console.log('All participants:', participants);
});

// Meeting state changed
videoConference.subscribe(VideoEvent.MEETING_STATE_UPDATE, (state) => {
  console.log('Meeting state:', state);
  // States: INITIALIZING, READY_TO_JOIN, CONNECTING, CONNECTED, etc.
});
```

### Video Methods

```javascript
// Toggle controls
videoConference.toggleMicrophone();
videoConference.toggleCamera();
videoConference.toggleScreenShare();
videoConference.toggleRecording();  // Host only
videoConference.toggleChat();

// Leave meeting
videoConference.leave();

// Kick participant (host only)
videoConference.kickParticipant(participantId);
```

---

## 5. Self-Hosting Implementation Plan

### Phase 1: Backend Services Setup (CRITICAL)

#### 1.1 REST API Server

**Recommended Tech Stack**:
- Node.js + Express.js
- PostgreSQL or MongoDB
- Redis (for caching)

**Implementation Steps**:

```bash
# Create Node.js project
mkdir superviz-api
cd superviz-api
npm init -y
npm install express cors body-parser pg redis jsonwebtoken
```

**Sample API Server** (`server.js`):

```javascript
const express = require('express');
const cors = require('cors');
const bodyParser = require('body-parser');

const app = express();
app.use(cors());
app.use(bodyParser.json());

// Database connection (use your DB)
const { Pool } = require('pg');
const pool = new Pool({
  host: 'localhost',
  database: 'superviz',
  user: 'postgres',
  password: 'password',
  port: 5432
});

// API Key validation
app.post('/user/checkapikey', async (req, res) => {
  const { apiKey } = req.body;

  try {
    const result = await pool.query(
      'SELECT * FROM api_keys WHERE key = $1 AND active = true',
      [apiKey]
    );

    if (result.rows.length === 0) {
      return res.status(401).json({ error: 'Invalid API key' });
    }

    res.json({
      success: true,
      userId: result.rows[0].user_id
    });
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
});

// Component limits
app.get('/user/check_limits_v2', async (req, res) => {
  const apiKey = req.headers.apikey;

  // Fetch from database
  const limits = {
    presence: 200,
    video: 16,
    realtime: 200,
    comments: 200,
    whoIsOnline: 200
  };

  res.json({ limits });
});

// Immersive config
app.post('/immersive-config', async (req, res) => {
  res.json({
    features: {
      comments: true,
      video: true,
      presence: true
    }
  });
});

// Watermark
app.post('/user/watermark', async (req, res) => {
  res.json({ message: false }); // or true for watermark
});

// Annotations CRUD
app.post('/annotations', async (req, res) => {
  const { roomId, groupId, userId, position, comments } = req.body;
  const apiKey = req.headers.apikey;

  try {
    const result = await pool.query(
      `INSERT INTO annotations (room_id, group_id, user_id, position, created_at)
       VALUES ($1, $2, $3, $4, NOW()) RETURNING *`,
      [roomId, groupId, userId, JSON.stringify(position)]
    );

    res.json(result.rows[0]);
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
});

app.get('/annotations', async (req, res) => {
  const { roomId } = req.query;

  try {
    const result = await pool.query(
      'SELECT * FROM annotations WHERE room_id = $1 ORDER BY created_at DESC',
      [roomId]
    );

    res.json(result.rows);
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
});

// Comments CRUD
app.post('/comments', async (req, res) => {
  const { annotationId, userId, text, mentions } = req.body;

  try {
    const result = await pool.query(
      `INSERT INTO comments (annotation_id, user_id, text, created_at)
       VALUES ($1, $2, $3, NOW()) RETURNING *`,
      [annotationId, userId, text]
    );

    res.json(result.rows[0]);
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
});

// Participants
app.post('/participants', async (req, res) => {
  const { id, name, email, avatar } = req.body;

  try {
    const result = await pool.query(
      `INSERT INTO participants (id, name, email, avatar, created_at)
       VALUES ($1, $2, $3, $4, NOW())
       ON CONFLICT (id) DO UPDATE SET name = $2, email = $3, avatar = $4
       RETURNING *`,
      [id, name, email, JSON.stringify(avatar)]
    );

    res.json(result.rows[0]);
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
});

// Activity logging
app.post('/activity', async (req, res) => {
  const { userId, groupId, groupName, meetingId, product } = req.body;

  try {
    await pool.query(
      `INSERT INTO activity (user_id, group_id, group_name, meeting_id, product, timestamp)
       VALUES ($1, $2, $3, $4, $5, NOW())`,
      [userId, groupId, groupName, meetingId, product]
    );

    res.json({ success: true });
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
});

// Start server
const PORT = process.env.PORT || 3000;
app.listen(PORT, () => {
  console.log(`SuperViz API running on port ${PORT}`);
});
```

**Database Schema**:

```sql
CREATE TABLE api_keys (
  id SERIAL PRIMARY KEY,
  key VARCHAR(255) UNIQUE NOT NULL,
  user_id VARCHAR(255) NOT NULL,
  active BOOLEAN DEFAULT true,
  created_at TIMESTAMP DEFAULT NOW()
);

CREATE TABLE annotations (
  id SERIAL PRIMARY KEY,
  room_id VARCHAR(255) NOT NULL,
  group_id VARCHAR(255),
  user_id VARCHAR(255),
  position JSONB,
  resolved BOOLEAN DEFAULT false,
  created_at TIMESTAMP DEFAULT NOW()
);

CREATE TABLE comments (
  id SERIAL PRIMARY KEY,
  annotation_id INTEGER REFERENCES annotations(id),
  user_id VARCHAR(255),
  text TEXT,
  created_at TIMESTAMP DEFAULT NOW()
);

CREATE TABLE participants (
  id VARCHAR(255) PRIMARY KEY,
  name VARCHAR(255),
  email VARCHAR(255),
  avatar JSONB,
  created_at TIMESTAMP DEFAULT NOW()
);

CREATE TABLE activity (
  id SERIAL PRIMARY KEY,
  user_id VARCHAR(255),
  group_id VARCHAR(255),
  group_name VARCHAR(255),
  meeting_id VARCHAR(255),
  product VARCHAR(255),
  timestamp TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_annotations_room ON annotations(room_id);
CREATE INDEX idx_comments_annotation ON comments(annotation_id);
CREATE INDEX idx_activity_user ON activity(user_id);
```

#### 1.2 Socket.IO Server

```bash
mkdir superviz-socketio
cd superviz-socketio
npm init -y
npm install socket.io express cors
```

**Socket.IO Server** (`socket-server.js`):

```javascript
const express = require('express');
const { createServer } = require('http');
const { Server } = require('socket.io');
const cors = require('cors');

const app = express();
app.use(cors());

const httpServer = createServer(app);
const io = new Server(httpServer, {
  cors: {
    origin: '*',
    methods: ['GET', 'POST']
  },
  path: '/socket.io'
});

// Room storage
const rooms = new Map();

// Middleware: Validate API key
io.use((socket, next) => {
  const apiKey = socket.handshake.auth.apiKey;

  if (!apiKey) {
    return next(new Error('API key required'));
  }

  // Validate API key (call your API or check database)
  // For demo, we'll accept any key
  socket.apiKey = apiKey;
  socket.userId = socket.handshake.auth.userId || socket.id;
  next();
});

// Connection handler
io.on('connection', (socket) => {
  console.log('Client connected:', socket.id);

  // Room management
  socket.on('room.join', (roomId) => {
    socket.join(roomId);

    if (!rooms.has(roomId)) {
      rooms.set(roomId, {
        participants: new Map(),
        history: []
      });
    }

    console.log(`Socket ${socket.id} joined room ${roomId}`);
  });

  socket.on('room.leave', (roomId) => {
    socket.leave(roomId);
    const room = rooms.get(roomId);

    if (room) {
      room.participants.delete(socket.id);
    }

    console.log(`Socket ${socket.id} left room ${roomId}`);
  });

  // Presence management
  socket.on('presence.get', (roomId) => {
    const room = rooms.get(roomId);

    if (room) {
      const presences = Array.from(room.participants.values());
      socket.emit('presence.get', {
        roomId,
        presences,
        connectionId: socket.id,
        timestamp: Date.now()
      });
    } else {
      socket.emit('presence.get', {
        roomId,
        presences: [],
        connectionId: socket.id,
        timestamp: Date.now()
      });
    }
  });

  socket.on('presence.update', (roomId, data) => {
    const room = rooms.get(roomId);

    if (room) {
      // Store participant data
      room.participants.set(socket.id, {
        connectionId: socket.id,
        ...data,
        timestamp: Date.now()
      });

      // Broadcast to all in room except sender
      socket.to(roomId).emit('presence.update', {
        connectionId: socket.id,
        ...data,
        timestamp: Date.now()
      });
    }
  });

  // Custom room events
  socket.on('room.emit', ({ roomId, eventName, data }) => {
    const room = rooms.get(roomId);

    if (room) {
      const event = {
        eventName,
        data,
        connectionId: socket.id,
        timestamp: Date.now()
      };

      // Store in history
      room.history.push(event);

      // Broadcast to room
      io.to(roomId).emit(`room.${eventName}`, event);
    }
  });

  socket.on('room.history', ({ roomId }, callback) => {
    const room = rooms.get(roomId);

    if (room && callback) {
      callback({ events: room.history });
    } else if (callback) {
      callback({ events: [] });
    }
  });

  // Disconnect handler
  socket.on('disconnect', () => {
    console.log('Client disconnected:', socket.id);

    // Remove from all rooms
    rooms.forEach((room, roomId) => {
      if (room.participants.has(socket.id)) {
        room.participants.delete(socket.id);

        // Notify others
        socket.to(roomId).emit('presence.leave', {
          connectionId: socket.id,
          timestamp: Date.now()
        });
      }
    });
  });
});

const PORT = process.env.PORT || 3001;
httpServer.listen(PORT, () => {
  console.log(`Socket.IO server running on port ${PORT}`);
});
```

#### 1.3 Video Conference Service

**Option 1: Use Jitsi Meet (Recommended)**

```bash
# Deploy Jitsi Meet with Docker
git clone https://github.com/jitsi/docker-jitsi-meet
cd docker-jitsi-meet
cp env.example .env

# Configure .env
# Set your domain, ports, etc.

docker-compose up -d
```

**Option 2: Build Custom with LiveKit**

```bash
npm install livekit-client livekit-server-sdk
```

**Option 3: Use Daily.co API** (Easiest, commercial)

```javascript
// Daily.co provides hosted video infrastructure
const { DailyIframe } = require('@daily-co/daily-js');

const callFrame = DailyIframe.createFrame({
  iframeStyle: {
    width: '100%',
    height: '100%',
    border: 0
  }
});

callFrame.join({ url: 'https://your-domain.daily.co/room-name' });
```

#### 1.4 CDN Setup

```bash
# Using AWS S3 + CloudFront
aws s3 mb s3://superviz-cdn
aws s3 cp ./static s3://superviz-cdn/static --recursive

# Or use any static file server
npm install express
```

**Simple CDN Server** (`cdn-server.js`):

```javascript
const express = require('express');
const path = require('path');
const cors = require('cors');

const app = express();
app.use(cors());

// Serve static files
app.use('/static', express.static(path.join(__dirname, 'static')));

const PORT = 3002;
app.listen(PORT, () => {
  console.log(`CDN server running on port ${PORT}`);
});
```

---

### Phase 2: Configure SDK to Use Your Servers

#### 2.1 Update Socket Client Configuration

**File**: Create `.remote-config.js` in your project:

```javascript
export default {
  remoteConfig: {
    apiUrl: 'https://your-api-server.com',  // Your REST API
    conferenceLayerUrl: 'https://your-video-service.com'  // Your video iframe
  }
};
```

#### 2.2 Modify Socket Client Server URL

**IMPORTANT**: You'll need to fork and modify the SuperViz packages:

**File**: `packages/socket-client/src/config/index.ts`

```typescript
export const config: Config = ConfigSchema.parse({
  serverUrl: 'https://your-socketio-server.com',  // Change this
});
```

#### 2.3 Build Modified Packages

```bash
cd /home/user/superviz
pnpm install
pnpm run build
```

#### 2.4 Publish to Private NPM Registry (Optional)

```bash
# Configure private npm registry
npm set registry https://your-private-npm.com

# Publish packages
cd packages/socket-client
npm publish --access restricted

cd ../sdk
npm publish --access restricted
```

---

### Phase 3: Deploy Your Application

```javascript
// Your application code
import SuperVizRoom from './modified-sdk'; // Your forked version

const superviz = await SuperVizRoom('YOUR_CUSTOM_API_KEY', {
  roomId: 'my-room',
  participant: {
    id: 'user-123',
    name: 'John Doe'
  },
  group: {
    id: 'org-id',
    name: 'Organization'
  },
  environment: 'local' // Use .remote-config.js
});

// Add components
const video = superviz.addComponent('videoConference');
const presence = superviz.addComponent('presence');
```

---

## 6. Configuration Summary

### Required Environment Variables

```bash
# API Server
API_PORT=3000
DATABASE_URL=postgresql://user:pass@localhost:5432/superviz
REDIS_URL=redis://localhost:6379

# Socket.IO Server
SOCKETIO_PORT=3001
CORS_ORIGIN=*

# Video Service
VIDEO_PORT=8080
TURN_SERVER_URL=turn:your-turn.com:3478
TURN_USERNAME=user
TURN_PASSWORD=pass
STUN_SERVER_URL=stun:stun.l.google.com:19302

# CDN
CDN_PORT=3002
STATIC_FILES_PATH=./static

# Matterport
MATTERPORT_API_KEY=your-matterport-key
MATTERPORT_MODEL_ID=your-model-id

# Remote Config
REMOTE_CONFIG_URL=https://your-config-server.com
```

---

## 7. Hosting Checklist

### Backend Services
- [ ] REST API server deployed and accessible
- [ ] PostgreSQL database set up with schema
- [ ] Socket.IO server running on separate domain
- [ ] Video conference service deployed (Jitsi/LiveKit/Daily)
- [ ] CDN or static file server for assets
- [ ] TURN/STUN servers configured
- [ ] SSL certificates for all services

### SDK Configuration
- [ ] Fork SuperViz repository
- [ ] Update `socket-client/src/config/index.ts` with your Socket.IO URL
- [ ] Create `.remote-config.js` with your API and video URLs
- [ ] Build all packages (`pnpm run build`)
- [ ] Publish to private npm or use locally

### Matterport Integration
- [ ] Matterport SDK key obtained
- [ ] Matterport model ID available
- [ ] `@superviz/matterport-plugin` installed
- [ ] Iframe setup complete
- [ ] Presence3D component initialized

### Video Integration
- [ ] Video service URL configured
- [ ] TURN/STUN servers tested
- [ ] `@superviz/video` installed
- [ ] VideoConference component initialized
- [ ] Participant types configured

### Testing
- [ ] API endpoints responding correctly
- [ ] Socket.IO connections established
- [ ] Presence updates broadcasting
- [ ] Video calls connecting
- [ ] Matterport avatars appearing
- [ ] Comments/annotations persisting

---

## 8. Estimated Costs & Complexity

### Development Effort

| Component | Estimated Time | Complexity |
|-----------|---------------|------------|
| REST API Server | 2-4 weeks | Medium |
| Socket.IO Server | 1-2 weeks | Medium |
| Video Service (Jitsi) | 1 week (deployment) | Low (if using Jitsi) |
| Video Service (Custom) | 6-12 weeks | High |
| CDN Setup | 1 day | Low |
| SDK Modifications | 1 week | Medium |
| Integration Testing | 2-3 weeks | Medium |
| **Total (using Jitsi)** | **2-3 months** | **Medium** |
| **Total (custom video)** | **4-6 months** | **High** |

### Infrastructure Costs (Monthly)

| Service | AWS Cost Estimate | Self-Hosted Estimate |
|---------|------------------|---------------------|
| API Server (t3.medium) | $35 | - |
| Database (RDS PostgreSQL) | $50 | - |
| Socket.IO Server (t3.small) | $17 | - |
| Video Service (Jitsi on t3.large) | $75 | - |
| TURN Server (t3.small) | $17 | - |
| CDN (CloudFront) | $5-50 | - |
| Load Balancer | $20 | - |
| **Total** | **$219-269/month** | **~$100-150/month** |

For self-hosted on dedicated server:
- 1 server with 8 cores, 16GB RAM, 500GB SSD
- Estimated: $100-150/month (DigitalOcean, Linode, etc.)

---

## 9. Alternative Approach: Hybrid Solution

If full self-hosting is too complex, consider:

### Option 1: Use SuperViz Cloud + Custom Backend
- Use SuperViz's Socket.IO and video services
- Self-host only the REST API for your data
- Reduces complexity significantly

### Option 2: Use Third-Party Services
- **Video**: Daily.co, Agora.io, Vonage Video API
- **Real-time**: Pusher, Ably
- **Database**: Your own PostgreSQL/MongoDB
- Integration time: 2-4 weeks

### Option 3: Open Source Alternatives
Consider these complete solutions:
- **Jitsi Meet** - Full video conferencing
- **Element (Matrix)** - Real-time collaboration
- **BigBlueButton** - Web conferencing system

---

## 10. Key Files Reference

### Configuration Files
- `/home/user/superviz/packages/socket-client/src/config/index.ts:11` - Socket.IO server URL
- `/home/user/superviz/packages/room/.remote-config.js:3` - API and video URLs
- `/home/user/superviz/packages/sdk/src/services/api/index.ts` - API endpoints
- `/home/user/superviz/packages/sdk/src/services/remote-config-service/index.ts:8` - Remote config service

### Matterport Integration
- `/home/user/superviz/packages/matterport/src/services/adapter.ts` - Main Presence3D class (1,104 lines)
- `/home/user/superviz/packages/matterport/src/services/comments-adapter.ts` - MatterportPin class (565 lines)
- `/home/user/superviz/apps/playground/src/pages/matterport.tsx` - Example implementation

### Video Integration
- `/home/user/superviz/packages/video/src/services/video-manager/index.ts` - Core video manager (645 lines)
- `/home/user/superviz/packages/video/src/components/video-conference/index.ts` - VideoConference component
- `/home/user/superviz/packages/sdk/src/components/video/index.ts` - SDK video wrapper

---

## Conclusion

**Self-hosting SuperViz is possible but requires significant effort**:

1. **Minimum Requirements**: 4 backend services (REST API, Socket.IO, Video, CDN)
2. **Recommended Approach**: Use Jitsi Meet for video, build custom REST API and Socket.IO server
3. **Timeline**: 2-3 months for initial deployment
4. **Ongoing**: Maintenance, scaling, monitoring

**Next Steps**:
1. Set up development environment for backend services
2. Deploy REST API with PostgreSQL
3. Deploy Socket.IO server
4. Deploy Jitsi Meet for video
5. Fork and modify SuperViz SDK packages
6. Test Matterport and video integration
7. Deploy to production with SSL

---

## Additional Resources

### Official Documentation
- SuperViz SDK: https://docs.superviz.com
- Matterport SDK: https://matterport.github.io/showcase-sdk/
- Socket.IO: https://socket.io/docs/
- Jitsi Meet: https://jitsi.github.io/handbook/

### Support
For questions or assistance with implementation, refer to:
- SuperViz GitHub: https://github.com/SuperViz/superviz
- SuperViz Issues: https://github.com/SuperViz/superviz/issues

---

**Report End**
