# Installation

The bot installation is simple:

* Download the desired release of the bot from [here](https://github.com/alex-j-butler/tf2-booking/releases).
* Modify the example configuration and save it as `config.json`.
* Run the bot with `./tf2-booking-amd64`.

Note: Currently the bot only works correctly on Linux.

## Bot Configuration
```json
{
    "discord_token": "discord bot token",
    "default_channel": "channel id",
    "acceptable_channels":
    [
        "channel id"
    ],

    "max_idle_minutes": 2,
    "min_players": 2,

    "discord_debug": false,

    "report_duration": "2m",

    "error_threshold": 1,
    "notification_users":
    [
        "user id"
    ],

    "booking_duration": "4h",
    "booking_extend_duration": "2h",
    "booking_warning_duration": "10m",
    "booking_duration_text": "4 hours",
    "booking_extend_duration_text": "2 hours",
    "booking_warning_duration_text": "10 minutes",

    "servers":
    [
        {
            "name": "Server name",
            "path": "/home/example/example_server",
            "address": "127.0.0.1:27015",
            "session_name": "server_session"
        }
    ]
}
```

* `discord_token`: The Discord token of the bot account to connect with.
* `default_id`: The ID of the default Discord channel to send unbooking messages to.
* `acceptable_channels`: Array of channels to allow booking commands from.
* `max_idle_minutes`: Number of minutes that a server is allowed to be idle before unbooking.
* `min_players`: Number of players on the server for the server to be considered 'not idle'.
* `discord_debug`: Whether to print debug messages from the Discord client.
* `report_duration`: Delay between the `!report` command can be used.
* `error_threshold`: Amount of query errors before a notification is sent.
* `notification_users`: Array of Discord IDs to send notifications to.
* `booking_duration`: Duration of server booking.
* `booking_extend_duration`: Duration of server booking extension.
* `booking_warning_duration`: How long before the booking ending to send the warning message.
* `booking_duration_text`: Duration text for `booking_duration`
* `booking_extend_duration_text`: Duration text for `booking_extend_duration`
* `booking_warning_duration_text`: Duration text for `booking_warning_duration`
* `servers`: Array of server objects to use for booking.

## Server object

```json
{
    "name": "Server name",
    "path": "/home/example/example_server",
    "address": "127.0.0.1:27015",
    "session_name": "server_session"
}
```

* `name`: Display name of the server.
* `path`: Path of the server.
* `address`: IP address and Port of the server.
* `session_name`: Name of the `tmux` session of the server.

# Server configuration

The TF2 booking bot does not manage the TF2 server processes, instead it is designed to run pre-made scripts (eg. Bash scripts) that are used to start/stop/restart/update the TF2 server itself.

The bot sends commands to the TF2 server through an RCON connection and a `tmux` session (using the `tmux send-keys` command), this means that the RCON port of the server must be accessible to the booking bot, and the server must be running within a `tmux` session.

## Recommended CVars/Commands

* `logaddress_add <bot address>:3001`: This command adds a UDP logging destination, which points to the UDP server the booking bot is listening on. This is used to handle ingame commands (eg. `!time` and `!report`), by parsing the log lines, looking for the `say` command.
* `log on`: This enables server logging, which is required as explained above.

The server cfgs should not set the RCON password or Server password (`rcon_password`, `sv_password`).