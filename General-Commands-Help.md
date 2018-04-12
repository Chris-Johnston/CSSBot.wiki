# General Commands Help

This page will list information to use the general commands.

All examples are case-insensitive. `?ping` will work the same as `?PING`.

## Ping

A basic ping/pong command that replies back with the text "Pong!".

Example: `?ping`

## Echo

A simple echo command that replies back with the text that you provide.

Example: `?echo test`

## About / GitHub

Replies back with a link to this GitHub repository, where users can find more information about the bot.

Example: `?about`, `?github`

## Cleanup

**Requires the Manage Messages permission.**

Searches through an amount of messages less than 25,
if they were sent by CSSBot, then they get deleted.
Also will attempt to delete the message that issued the
command.

Example: `?cleanup 25`

## Invite Link

**Requires the user permission to embed links.**

Replies back with text explaining how to invite the bot to the server, and the invite link for it.

Example: `?InviteLink`

## Debug

Replies back with debug information about the bot,
including it's uptime, memory usage, and count of number
of servers it is in.

Example: `?debug`
