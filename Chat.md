The `Chat` widget connects to ON4KST. Set your login under `Settings` → `Chat` → `ON4KST`.

<img src="https://foldynl.github.io/QLog/screens/on4kstchat.png" width="60%" height="60%">

Each connected room opens in its own tab, with the main chat pane, the user list, and the valuable messages pane.

## Main Chat Pane

The primary chat pane serves as the central hub for displaying chat  messages received from the server. Messages within this pane are  distinguished by various colors, each indicating the message's purpose and source:

| Color | Description |
|-------|-------------|
|$$\color{cyan}{Cyan}$$| messages represent general messages sent by participants in the chat room.|
|$$\color{green}{Green}$$| messages that mention your Callsign or originate from a user selected from the User List|
|$$\color{red}{Red}$$| Highlighted messages, which meet specific conditions for emphasis (more about these conditions will be explained later)|
|$$\color{lightgray}{Light Gray}$$| messages you've sent|

Use the message field to chat or send a command. Open a room from the room selector to switch rooms. Double-click a callsign in the user list or a message in the main pane to address that station. QLog sends messages as `/cq selected_callsign message` while the recipient is shown beside the field. Clear the recipient to return to general chat.

| Context Menu Field    | Description                                                  |
| --------------------- | ------------------------------------------------------------ |
| Show About Me Only    | Keep messages mentioning your callsign. Highlighted messages, messages from the selected recipient, and server responses also stay visible. |
| Suppress User To User | Hide messages between individual users. Highlighted messages and messages from the selected recipient also stay visible. |
| Highlight             | Toggle message Highlighting on or off based on predefined rules. |
| Highlight Rules       | Access and edit the rules governing message Highlighting.    |

### Highlight Rules

An operator has an option to define a series of rules that, when met,  message will have a red color. Each rule has its own name, which is then displayed in the given red message. So it is possible to see which rules were triggered.

## User List

The User List shows the callsigns, gridsquares, and other details of the stations in the room. Callsign colors reflect the station's log status for the band and mode in **New QSO**.

The User List and Callsign Colors are refreshed every 3 minutes which means the information can be delayed.

The Chat layer on the [[Online/Offline Maps]] shows stations from the selected room at their reported gridsquares.

| Context Menu Field | Description                                             |
| ------------------ | ------------------------------------------------------- |
| Prepare QSO        | Callsign and grid is transferred to the new QSO window. |
| Beam               | Aim the antenna at the selected station when a rotator is connected and the station has a valid grid. |
| Column Visibility  | Column visibility setting                               |

## Valuable Messages

This is a pane where important messages for the operator are displayed. It is actually a selection of messages from the main window. The valuable messages are: 

- Messages where your Callsign is mentioned 
- Messages from the selected Callsign from the User List
- All highlighted messages
- Messages you send

| Context Menu Field | Description      |
| ------------------ | ---------------- |
| Clear Messages     | Clear the window |

By default, this pane is not displayed. But it can be pulled up from the bottom of the Main Chat pane, as shown in the picture below



<img src="https://foldynl.github.io/QLog/screens/kst_important_msg.gif" width="60%" height="60%">



## Unread Messages

If there is any activity within a Chat room tab that is not currently open, QLog will notify the user by displaying the number of unread  messages in that tab. This information is presented as two numbers:  `number of valuable messages/number of unread messages`. The  counters are reset when the operator switches to the tab.

<img src="https://foldynl.github.io/QLog/screens/on4kst_numbers.png" width="30%" height="30%">
