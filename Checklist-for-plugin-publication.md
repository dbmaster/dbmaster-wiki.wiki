1. help text - within browser - per tool
    1. Describe parameters
1. description - on the size
1. Add installation instructions
1. Add screenshots
    1. Screenshots are described in file src\main\resources\META-INF\screenshots.txt
    1. Every line in screenshot.txt should be in format [filename]=[description]
    1. Screenshots should be placed into folder src\main\resources\META-INF
    1. Best size for screenshots is 600x372 px
1. Describe the plugin in pom.xml
    1. Describe tags; use comma as separator (XPath - project.build.plugins.plugin.configuration.instructions.Tags)
    1. Add author (XPath - project.build.plugins.plugin.configuration.instructions.Author)
1. Release notes (what's new) into src\main\resources\META-INF\release-notes.html
