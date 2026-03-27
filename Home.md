
<img width="1239" height="216" alt="Screenshot 2026-01-20 235753" src="https://github.com/user-attachments/assets/306b758a-90ee-4319-8f37-9f27af8569ec" />

---

# Welcome
This Wiki is used to provide more Information on how to use commands and which one are available.

## How to execute Commands
Press `F2` while in game, then a command bar should appear

Any command can be typed and it will show possible results <br>
Commands have aliases so they can be also typed <br>
The command bar supports `tab` completion and `arrow key` navigation through the list of possible commands

## Command Convention
This format is used to thoroughly describe the functionality of a command.

### <img width="17" height="17" alt="MethodBlock" src="https://github.com/user-attachments/assets/c77cfb71-6b55-4361-8442-1bb2ea1cb5bb" /> commandName
**Aliases** <br>
What you can also type to run the command

**Description** <br>
A quick description on what the command can do

**Arguments** <br>
What the command needs to have it executed

**Permission Level** <br>
What Rank you need to execute the command

## Tags
I sometimes put tags next to commands to tell special cases for them

| Tag | Meaning |
|---|---|
|`Not Implemented` | I added the command to this wiki but it's not implemented yet |
|`Not live` | I implemented the command but it's not available on the current servers |
|`Disabled` | Kill-Switched the command because of instability |
|`Performance Heavy` | Don't use this often |
|`Broken` | It doesn't work as intended or doesn't work at all |

## Response Codes
After each execution of a command that's reaching the client, a response Code will appear <br>
at the beginning of the reply inside the command line.

It's basically an **[HTTP Response Code](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status)**, but here's a table explaining what the code means

| Response Code | Meaning |
| --- | --- |
| `200` | Successful execution |
| `400` | Request is invalid |
| `500` | Client did an error |
| `504` | Client took too long to respond |