# Temporary Chat Platform

A real-time chat application where people can connect using simple 6-character codes. No login required - just create or join a chat room and start chatting!

## Features

- **No Registration Required**: Start chatting immediately without creating an account
- **Room Code System**: Create or join chat rooms using 6-character codes
- **Real-time Messaging**: Instant message delivery using WebSockets
- **Owner Controls**: Room creators can close the chat, disconnecting all users
- **Auto-generated Usernames**: Fun, random usernames for each user
- **Responsive Design**: Works on desktop and mobile devices
- **Temporary Rooms**: Chats disappear when the owner closes them or when empty

## How It Works

1. **Create a Chat**: Click "Create New Chat" to generate a unique 6-character room code
2. **Share the Code**: Share the room code with others you want to chat with
3. **Join a Chat**: Enter a room code to join an existing chat
4. **Start Chatting**: Send messages in real-time with other users
5. **Close Room**: Room owners can close the chat, disconnecting all users

## Installation & Setup

### Prerequisites
- Node.js (version 14 or higher)
- npm (comes with Node.js)

### Installation Steps

1. **Clone or download the project files**
2. **Install dependencies**:
   ```bash
   npm install
   ```

3. **Start the server**:
   ```bash
   npm start
   ```
   Or for development with auto-restart:
   ```bash
   npm run dev
   ```

4. **Open your browser** and go to:
   ```
   http://localhost:3000
   ```

## Usage

### Creating a Chat Room
1. Click "Create New Chat" on the landing page
2. Wait for your unique 6-character room code to be generated
3. Share this code with others
4. Click "Start Chatting" to enter the chat room

### Joining a Chat Room
1. Click "Join Existing Chat" on the landing page
2. Enter the 6-character room code
3. Click "Join" to enter the chat room

### Chat Features
- **Send Messages**: Type in the message box and press Enter or click Send
- **User Count**: See how many users are currently in the room
- **Leave Room**: Click "Leave" to exit the chat
- **Close Room** (Owner Only): Click "Close Room" to shut down the chat for everyone

## Technical Details

### Architecture
- **Frontend**: Vanilla HTML, CSS, and JavaScript
- **Backend**: Node.js with Express
- **Real-time Communication**: Socket.IO for WebSocket connections
- **Room Management**: In-memory storage with automatic cleanup

### Key Components
- `server.js`: Main server file with Socket.IO setup
- `index.html`: Main application interface
- `style.css`: Modern, responsive styling
- `script.js`: Client-side JavaScript for chat functionality

### Room System
- Each room has a unique 6-character code (letters and numbers)
- Maximum 10 users per room
- Rooms are automatically deleted when empty
- Owner can manually close rooms, disconnecting all users

### Security Features
- No persistent data storage
- Rooms are temporary and self-destructing
- No user authentication required
- Input validation and sanitization

## Development

### Project Structure
```
temp-chat-platform/
├── package.json          # Dependencies and scripts
├── server.js             # Main server file
├── index.html            # Main HTML file
├── style.css             # CSS styling
├── script.js             # Client-side JavaScript
└── README.md             # This file
```

### Available Scripts
- `npm start`: Start the production server
- `npm run dev`: Start development server with auto-restart

### Customization
- Modify `MAX_USERS_PER_ROOM` in `server.js` to change room capacity
- Update `ROOM_CODE_LENGTH` to change code length
- Customize styling in `style.css`
- Add features by extending the Socket.IO event handlers

## Browser Compatibility
- Chrome (recommended)
- Firefox
- Safari
- Edge
- Mobile browsers

## Troubleshooting

### Common Issues
1. **Port already in use**: Change the PORT in `server.js` or kill the process using port 3000
2. **Dependencies not installing**: Make sure you have Node.js and npm installed
3. **Connection issues**: Check that the server is running and accessible

### Getting Help
- Check the browser console for JavaScript errors
- Check the server console for backend errors
- Ensure all dependencies are properly installed

## License
MIT License - feel free to use and modify as needed!

---

**Enjoy your temporary chats!** 🚀

"# tempgopichat" 
