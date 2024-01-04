Quick Announcements is simple to setup and configure, upon the first startup of the plugin a folder will be created called `quickannouncements`. In this folder you will find the config.yml responsible for the announcement message creations.

## The Config
Lets go through the config step by step. 

The first thing you'll see is the time unit:
```yaml
  # Time interval between each announcement
  # The allowed time units are: seconds, minutes, hours (not case-sensitive)
  time_unit: "seconds"
```
This is pretty self explanatory. It represents the time duration type between announcements. This setting applies to all announcements, so if you set it to, for example, seconds then the `interval` between announcements will be seconds.

```yaml
  # Cool-down between each announcement
  interval: 5
```
This is the time duration itself, it represents the cool-down between each announcement.

The second thing you will notice are the messages:
```yaml
  messages:
    help_message:
      - "Reload using: /qa reload"
      - "Send announcement to player using /qa send <player name> <announcement id>"
    reload_success: "Reload was successful"
    send_invalid: "Please provide player name and announcement id"
    send_success: "Announcement sent"
    send_404: "Announcement does not exist"
    send_player_404: "Player not online"
```
We'll quickly go over what each one represents.
1. The help message is a list, this message shows a lot of useful information so it being a list keeps it tidy for configuration.
2. Reload Success, this message is shown if the `/qa reload` command is a success
3. Send Invalid, this message shows up if you do not specify the player name and/or the announcement id when using the command `/qa send <player name> <announcement id>`
4. Send Success, this message shows up when the `/qa send` command is a success
5. Send 404, this message shows up when the announcement by the given id does not exist in the send command
6. Send Player 404, this message shows up when the player by the given username is not online in the send command

> [!NOTE]
> The messages are all deserialized to the MiniMessage format, meaning you can freely format the text using MiniMessage. 

Now we get to the main part, the announcements themselves.

```yaml
announcements:
  -
    id: "announcement_one"
    sequence: 1
    excluded_servers:
      - 'lobby'
    send_message:
      - 'line1'
      - '<rainbow>line2</rainbow>'
      - 'line3'
    title:
      title: "Test Title"
      subtitle: "test subtitle"
    send_actionbar: "test <rainbow>actionbar</rainbow>"
```
The announcements are a list of objects. Each object is one announcement. The object consists of the following attributes:
- id
- sequence
- excluded_servers
- send_message
- title
- subtitle
- send_actionbar

We'll go over what each one means.

1. The `id` attribute can be any string, this is used when sending an announcement to a specific player using the `/qa send` command
2. The `sequence` attribute is a integer, this represents the order in which the announcements will be sent. The lower the number the higher the priority that announcement will have in the sequence queue.
3. The `excluded_servers` attribute is a list of strings, here you can put all the servers you don't want to receive this specific announcement (case sensitive)
4. The `send_message` attribute is a list of strings, this is the chat text of the announcement
5. The `title` attribute is a string, this is the title of the announcement, leave blank if unwanted
6. The 'subtitle' attribute is a string, this is the subtitle, leave blank if unwanted
7. The `send_actionbar` attribute is a string, this is the text that will be shown in the actionbar, leave blank if unwanted

> [!NOTE]
> The `send_message`, `title`, `subtitle` and `send_actionbar` are all deserialized to the MiniMessage format, meaning you can freely format the text using MiniMessage.

## The Commands
The plugin currently consists of only two commands:
- `/qa reload`
- `/qa send <player> <id>`

1. The qa reload command will update the latest configuration and reset all announcements.
2. The qa send command consists of two attributes, the `player` attribute which is just the player's username who you want to send the announcement and the `id` attribute which is the id of the announcement you wish to send

These commands require the permission `qa.admin` in order to use.