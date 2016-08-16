# Welcome to the plugin.video.youtube2k wiki!
This Wiki is for the communication between the participants.
We'll rewrite the Kodi-Plugin YouTube from Bromix for a better understanding, to slim the code and improve maintainability.
An official Wiki will be announced in the official Kodi-Wiki before the release of this plugin.
Everybody is welcome to be part of us and help to code the plugin.

General Rules:
- First of all the (public) communication on GitHub is English in every case (PR, Wiki, comments in code)
- **Don't copy Bromix code!** It's easier for some parts but if you write it by yourself, you're able to explain what you where doing and what the code does.
- Good programmers write code that humans can understand.
- Keep the philosophy from python in mind (beautiful is better than ugly, simple is better than complex, ...)
- Be nice to each other and have fun :)

Programming Rules:
- If you work on a part of this plugin, write it in the associated WikiPage here on GitHub
  * If there is no WikiPage, create one. Index it on this page too.
- Try to commit every change on the code in GitHub.
- Keep the folder-structure in mind
- Give your variables accurate names (no i, k, l, var, str)
  * Prefix your variables followed prefixes, s for string, i for integer, c for char.. (eg. icounter, svideotitle,..)
- Follow [PEP8](https://www.python.org/dev/peps/pep-0008/). Most importantly use 4 spaces to indent, as these are functional in python.
- Use docstrings. At least write one sentence describing what the class/method/function does, ideally
  document arguments, member variables... too (see [Example Google Style Python Docstrings](http://sphinxcontrib-napoleon.readthedocs.io/en/latest/example_google.html) for an example and infos).
- Try to get your Code working! E.g. Don't commit an incomplete function to avoid errors in the next code.

Following parts need to be done:
  - Build additional Video-Item-class
  - Build API-Class for YouTube.
  - Build frontend for Kodi
  - Build a JSON-Class to send and receive data from YouTube
  - Find alternatives to search for videos (to lower the quota usage)
  - Fill this ToDo-List...