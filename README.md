# FunSnakes

FunSnakes is a real-time multiplayer snake game written in Python with PyQt5. One player runs the server, and other players connect from the client application. The server controls the game world, scores, collisions, respawning, and chat.

## Features

- Multiplayer gameplay over TCP/IP
- PyQt5 desktop interface
- Mouse and arrow-key controls
- Automatic snake respawning
- Live leaderboard
- In-game chat
- Player names and custom hex colors
- Optional SSL/TLS encryption
- 3000 x 3000 wrapping game world
- 850 randomly placed food items

## Requirements

- Python 3.6 or newer
- PyQt5
- Optional: `cryptography` for automatic SSL certificate generation
- A local network connection for multiplayer

Install the UI dependency:

```bash
pip install PyQt5
```

For automatic certificate generation, also install:

```bash
pip install cryptography
```

## Run the Game

The repository contains two main files:

| File | Purpose |
| --- | --- |
| `host.py` | Starts the game server |
| `client.py` | Opens the player application |

Open a terminal in the project folder.

### 1. Start the server

```bash
python host.py
```

In the server window:

1. Confirm the port, defaulting to `5000`.
2. Set the maximum number of players, defaulting to `20`.
3. Enable or disable SSL.
4. Select **Start Server**.
5. Share the displayed local IP address and port with players.

The server listens on all network interfaces.

### 2. Join from a client

On the host computer or another computer on the network:

```bash
python client.py
```

Enter:

- Server IP address
- Port `5000` unless you changed it
- Player name
- Snake color in hex format, such as `#FF5500`
- The same SSL setting used by the server

Select **Join Game**.

## How to Play

- Move the mouse toward where you want the snake to go.
- You can also use the arrow keys.
- Eat red food to increase your score and make your snake grow.
- Avoid colliding with another player's snake.
- Colliding with another snake eliminates you.
- You respawn automatically after 5 seconds.
- Snakes passing the edge of the world appear on the opposite edge.

### Scoring

- **+1 point** for each food item eaten
- **+10 points** for the player who eliminates another snake
- **Half of the previous score** is kept after respawning

The leaderboard shows the highest scores currently in the game.

## Controls

| Action | Control |
| --- | --- |
| Move | Mouse or arrow keys |
| Focus chat | `T` |
| Send chat | `Enter` or **Send** |

## Chat

Press `T`, type a message, and press `Enter`. Chat messages are sent to every connected player.

## Network and SSL

FunSnakes uses a client-server TCP architecture:

- `host.py` maintains the authoritative game state.
- `client.py` sends movement and chat messages to the server.
- The server updates the world and sends game state updates to players.
- Messages are exchanged as newline-separated JSON.

SSL/TLS is enabled by default in both applications. The server first looks for `server.crt` and `server.key` in the project folder. If they are missing, it tries to generate a self-signed certificate automatically.

The client and server SSL checkboxes must match. Disabling SSL makes setup simpler for a trusted local network but sends game and chat data without encryption.

## Project Structure

```text
FunSnakes/
|-- host.py       # Server and host UI
|-- client.py     # Player UI and network client
|-- README.md     # Project documentation
|-- server.crt    # SSL certificate, generated when needed
`-- server.key    # SSL private key, generated when needed
```

## Troubleshooting

### The client cannot connect

- Confirm that `host.py` is running and the server started successfully.
- Verify the IP address and port.
- Allow the application through Windows Firewall or another firewall.
- Confirm that both computers are on the same network.
- Ensure the host and client SSL settings match.

### SSL fails

- Select **Enable SSL** in both applications.
- Keep `server.crt` and `server.key` in the same folder as `host.py`.
- If automatic generation fails, create a certificate with OpenSSL:

  ```bash
  openssl req -x509 -newkey rsa:2048 -keyout server.key -out server.crt -days 365 -nodes
  ```

- For local testing only, you can disable SSL on both applications.

### The game is lagging

- Use a wired or stable network connection.
- Reduce the maximum number of players.
- Close other applications using network bandwidth.
- Run the server on a computer with sufficient resources.

### The snake does not move

- Click the game area so it has focus.
- Try arrow-key controls.
- Check the client log for connection or server errors.
- Rejoin the game if the connection was interrupted.

## Technical Summary

- **Language:** Python
- **UI:** PyQt5
- **Network:** TCP sockets
- **Messaging:** JSON
- **Security:** Optional SSL/TLS
- **Concurrency:** Python threads for networking and game updates
- **World size:** 3000 x 3000
- **Starting snake length:** 5 segments
- **Server tick rate:** 15 milliseconds per tick
- **Game state broadcast:** Every third tick

## Possible Future Improvements

- Power-ups and special abilities
- Team and battle royale modes
- Persistent player profiles
- Sound effects and themes
- Authentication and protected certificates
- Anti-cheat checks
- Network prediction and compression
