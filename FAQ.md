❓ Frequently Asked Questions (FAQ)
🔑 Where do I get my Nexus Mods API key?
Go to your Nexus Mods API page, log in, and generate a personal API key. Copy and paste it into the config.json file when prompted.

🛠️ What does the tool actually do?
The Batch Endorser Tool reads your Mod Organizer 2 profile, finds all mods installed via Nexus, and automatically sends endorsement requests through the Nexus Mods API.

📁 What is config.json, and how do I edit it?
config.json is automatically created the first time you run the tool. Open it in any text editor and enter:

Your Nexus API key

The path to your Mod Organizer 2 profile

Example:

json
Copy
Edit
{
  "nexus_api_key": "your-api-key-here",
  "mo2_profile_path": "C:/Modding/MO2/Profiles/Skyrim SE"
}
🖥️ Does the .EXE version require Python?
No! The .exe version is a standalone Windows executable. You don’t need Python installed to use it — just download and run.

🔐 Is my Nexus API key safe?
Yes. The tool encrypts your key locally, and it’s never transmitted or stored beyond your own device. You can delete your config at any time to remove all traces.

📦 Does this work with Wabbajack?
Partial support only (for now).
The tool currently works with Mod Organizer 2 profiles. Full Wabbajack integration is in development, and contributors are welcome!

🚫 Why are some mods not endorsed?
Some reasons include:

The mod was not downloaded from Nexus Mods

No Nexus mod ID could be detected

The mod was already endorsed

An API error or timeout occurred

Check the log for specific entries.

🔄 Can I re-run the tool later?
Yes! It will skip already-endorsed mods, so it's safe to run more than once.

🧪 How can I help test or contribute?
Check out the Contributing page. We welcome testers, feedback, coders, and documentation help.

📩 Still need help?
Open an [Issue on GitHub](https://github.com/YourUsername/Batch-Endorser/issues) or [DM me directly] if you're in the project Discord or modding servers.

[🔗 Back to Home](https://github.com/Azurewroth/endorser/wiki)