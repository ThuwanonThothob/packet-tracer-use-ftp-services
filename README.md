# Packet Tracer Lab: Use FTP Services

Use the FTP client in a PC's command prompt to connect to an FTP server, upload a file, rename it on the server, download it back, and delete it from the server.

**Tools:** Cisco Packet Tracer · **Topics:** FTP, client/server file transfer, TCP ports 20 and 21, command-line FTP commands

---

## Background

File Transfer Protocol (FTP) is a commonly used application for transferring files between clients and servers. The server runs the service, and clients connect, log in, and transfer files. FTP uses **port 21** as the server command (control) port to create the connection and **port 20** for data transfer.

## Key settings

| Item | Value |
|---|---|
| FTP server | `ftp.pka` / `209.165.200.226` |
| Subnet mask | `255.255.255.224` |
| Credentials | lab account provided by the activity |
| File | `sampleFile.txt` (26 bytes) |
| Client | PC-A, Command Prompt |

![Topology](screenshots/01-topology.png)

---

## Step-by-step guide

### Part 1: Upload a file to an FTP server

**Locate the file**
1. PC-A → **Desktop → Command Prompt**.
2. Enter `?` to list the available commands.
3. Enter `dir`. `sampleFile.txt` (26 bytes) is in `C:\`.

**Connect to the server**
```
C:\> ftp 209.165.200.226
```
Log in with the lab credentials. The server replies `230- Logged in`.

**Upload**
```
ftp> ?
ftp> dir                      # list files on the server
ftp> put sampleFile.txt       # upload
ftp> dir                      # verify the file is now on the server
```
A successful transfer ends with `[Transfer complete - 26 bytes]`.

![Upload](screenshots/02-upload.png)

### Part 2: Download a file from an FTP server

**Rename the file on the server**
```
ftp> rename sampleFile.txt sampleFile_FTP.txt
ftp> dir
```

**Download it**
```
ftp> get sampleFile_FTP.txt
ftp> quit
C:\> dir                      # sampleFile_FTP.txt is now on the PC
```

**Delete the file from the server**
1. Log in to the FTP server again.
2. Remove the file:
   ```
   ftp> delete sampleFile_FTP.txt
   ftp> quit
   ```

![Download and delete](screenshots/03-download-delete.png)

---

## FTP commands used

| Command | Purpose |
|---|---|
| `dir` | List files |
| `put` | Upload a file (PC → server) |
| `get` | Download a file (server → PC) |
| `rename` | Rename a file on the server |
| `delete` | Delete a file on the server |
| `quit` | Exit the FTP client |

Other commands shown by `?`: `cd`, `help`, `passive`, `pwd`.

## Question

**What command removes a file from the FTP server?**
`delete sampleFile_FTP.txt`

## Observations

- FTP uses two TCP connections: **port 21** for control (login, commands) and **port 20** for the file data.
- The `put` and `get` commands transfer in the direction of the verb: `put` sends a file to the server, `get` retrieves a file from it.
- Renaming and deleting are performed on the **server's** copy, not the local one.
- After `quit`, a new login is needed before further commands such as `delete`.

## Troubleshooting

| Problem | Fix |
|---|---|
| Cannot reach the server | `ping 209.165.200.226` first to verify connectivity |
| `ftp` command not recognized | Run it at the `C:\>` prompt, not from inside an existing `ftp>` session |
| File not found on `put` | Check the exact name and capitalization, and run `dir` on the PC to confirm it exists |
| `delete` fails after `quit` | Log in again. The previous session ended |
| Login rejected | Re-enter the username and password from the activity |

## What I learned

- How to connect to and authenticate with an FTP server from the command line
- Uploading, renaming, downloading, and deleting files with `put`, `rename`, `get`, and `delete`
- That FTP separates control (port 21) from data (port 20)
- Verifying each transfer with `dir` on both client and server

## Files

```
.
├── README.md
├── use-ftp-services.pka    # Packet Tracer activity file
└── screenshots/
    ├── 01-topology.png
    ├── 02-upload.png
    └── 03-download-delete.png
```

## Source

Based on the Cisco Networking Academy Packet Tracer activity *Use FTP Services*.
