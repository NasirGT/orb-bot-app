# ORB Bot

A phone dashboard for the ORB trading bot's alerts. It reads the bot's ntfy.sh
alert channel and shows whether the bot is online, today's trades and P&L, and
the alert history. The ntfy app keeps handling the actual phone notifications.

- The channel name is entered in the app (gear icon) and stays on the phone. It is never stored here.
- To customize: colours are the `--` variables at the top of the `<style>` block; timing and wording are the `CONFIG` block at the top of the `<script>`.
- Install on iPhone: open the Pages link in Safari, then Share > Add to Home Screen.
