There has been a request ([Issue #40](https://github.com/rdswift/picard-docs/issues/40)) to restructure the Picard User Guide document.  This wiki page is intended to provide an outline for the restructured document in a format that others can edit (with the edits tracked) in order to try to achieve some consensus before beginning the actual restructuring work.  When modifying this outline, please indicate the file name of any existing content, or **NEW** if the content needs to be developed.

-----

## Picard User Guide

### Part 1 - Introduction

1. **Introduction** \[about_picard/introduction.rst]
    1. **Picard can...** \[about_picard/introduction.rst]
    1. **Picard cannot...** \[about_picard/introduction.rst]
    1. **Limitations** \[about_picard/introduction.rst]
1. **How you can Contribute to the Project** \[about_picard/contributing.rst]
1. **Acknowledgements** \[about_picard/acknowledgements.rst]
    1. **Editor** \[about_picard/acknowledgements.rst]
    1. **Translation Teams** \[about_picard/acknowledgements.rst]
    1. **Contributors** \[about_picard/acknowledgements.rst]
1. **Glossary of Terms** \[about_picard/glossary.rst]

### Part 2 - Getting Started

1. **Download & Install Picard** \[getting_started/download.rst]
1. **Main Screen** \[getting_started/screen_main.rst]
1. **Status Icons** \[getting_started/status_icons.rst]
    1. **Album / Release Icons** \[getting_started/status_icons.rst]
    1. **Track Icons** \[getting_started/status_icons.rst]
1. **Configuration** \[config/configuration.rst]
    1. **Screen Setup** \[config/configuration.rst]
    1. **Action Options** \[config/configuration.rst]
    1. **Option Settings** \[config/configuration.rst]
        1. **General Options** \[config/options_general.rst]
        1. **Metadata Options** \[config/options_metadata.rst]
        1. **Tag Options** \[config/options_tags.rst]
        1. **Cover Art Options** \[config/options_cover.rst]
        1. **File Naming Options** \[config/options_filerenaming.rst]
        1. **Fingerprinting Options** \[config/options_fingerprinting.rst]
        1. **CD Lookup Options** \[config/options_cdlookup.rst]
        1. **Plugins Options** \[config/options_plugins.rst]
        1. **User Interface Options** \[config/options_interface.rst]
        1. **Scripting Options** \[config/options_scripting.rst]
        1. **Advanced Options** \[config/options_advanced.rst]

### Part 3 - Using Picard (Basic)

1. **General Usage** \[usage/using.rst]
    1. **Retrieving Album Information** \[usage/retrieve.rst]
    1. **Matching Files to Tracks** \[usage/match.rst]
    1. **Setting the Cover Art** \[usage/coverart.rst]
    1. **Saving Updated Files** \[usage/save.rst]
1. **Workflow Recommendations** \[workflows/workflows.rst]
    1. **When the CD is available** \[workflows/workflow_cd.rst]
    1. **When files are grouped by album** \[workflows/workflow_album.rst]
    1. **When files are not grouped but have some metadata** \[workflows/workflow_metadata.rst]
    1. **When files are not grouped and have little or no existing metadata** \[workflows/workflow_no_info.rst]

### Part 4 - Using Picard (Advanced)

1. **Other Picard Tasks** \[usage/other.rst]
    1. **Attaching a disc id to a release** \[usage/attach_disc_id.rst]
    1. **Submitting acoustic fingerprints** \[usage/submit_acoustid.rst]
    1. **Generating tags from file names** \[usage/tags_from_file_names.rst]
1. **Extending Picard** \[extending/extending.rst]
    1. **Plugins** \[extending/plugins.rst]
    1. **Scripts** \[extending/scripts.rst]
        1. **File Naming Script** \[extending/scripts.rst]
        1. **Tagging Scripts** \[extending/scripts.rst]
1. **Scripting** \[extending/scripting.rst]
    1. **Syntax** \[extending/scripting.rst]
    1. **Metadata Variables** \[extending/scripting.rst]
    1. **Scripting Functions** \[extending/scripting.rst]
1. **Tutorials** \[**NEW**]
    1. **Writing a file naming script** \[tutorials/naming_script.rst]
    1. **Understanding acoustic fingerprinting and AcoustIDs** \[tutorials/acoustid.rst]

### Part 5 - Developing Plugins for Picard

1. **Processing Order of Plugins and Scripts** \[extending/processing.rst]
    1. **Startup** \[extending/processing.rst]
    1. **Loading a Release** \[extending/processing.rst]
    1. **Loading Music Files** \[extending/processing.rst]
    1. **Adding / Removing Files** \[extending/processing.rst]
    1. **Saving Files** \[extending/processing.rst]
    1. **Removing Albums** \[extending/processing.rst]
    1. **Context Menus** \[extending/processing.rst]
1. **Picard's Plugins API** \[appendices/plugins_api.rst]
    1. **Plugin Metadata** \[appendices/plugins_api.rst]
    1. **Metadata Processors** \[appendices/plugins_api.rst]
    1. **Event Hooks** \[appendices/plugins_api.rst]
    1. **File Formats** \[appendices/plugins_api.rst]
    1. **Tagger Script Functions** \[appendices/plugins_api.rst]
    1. **Context Menu Actions** \[appendices/plugins_api.rst]
1. **Tutorials** \[**NEW**]
    1. **Developing a basic plugin** \[tutorials/write_plugin.rst]

### Part 6 - Frequently Asked Questions

1. **Configuration** \[faq/faq_config.rst]
    1. **Where is the Picard configuration saved?** \[faq/faq_config.rst]
    1. **I tagged a file in Picard, but iTunes is not seeing the tags!** \[faq/faq_config.rst]
    1. **My tags are truncated to 30 characters in Windows Media Player!** \[faq/faq_config.rst]
    1. **How do I tell Picard which browser to use?** \[faq/faq_config.rst]
1. **File Formats** \[faq/faq_file_formats.rst]
    1. **What formats does Picard support?** \[faq/faq_file_formats.rst]
    1. **What formats will Picard support?** \[faq/faq_file_formats.rst]
    1. **Which tags can Picard write to my files?** \[faq/faq_file_formats.rst]
    1. **How do I edit several tags at once? Why is it not easier to do so?** \[faq/faq_file_formats.rst]
    1. **The built-in audio player cannot play my file. Which formats does it support?** \[faq/faq_file_formats.rst]
    1. **I am using Fedora. Why doesn't acoustic fingerprinting work?** \[faq/faq_file_formats.rst]
1. **Using Picard** \[faq/faq_usage.rst]
    1. **How do I tag files with Picard?** \[faq/faq_usage.rst]
    1. **The green "Tagger" button disappeared from MusicBrainz.org, how do I get it back?** \[faq/faq_usage.rst]
    1. **I'm trying to load a release in Picard but all I'm seeing is "Couldn't load album" errors. What's up?** \[faq/faq_usage.rst]
    1. **I'm using macOS, where are my network folders or drives?** \[faq/faq_usage.rst]
    1. **macOS shows the app is damaged. How can I run Picard?** \[faq/faq_usage.rst]
    1. **Picard is installed on Linux as a Snap. How can I access removable media?** \[faq/faq_usage.rst]

### Part 7 - Troubleshooting

1. **General Troubleshooting** \[troubleshooting/troubleshooting.rst]
    1. **Getting Help** \[troubleshooting/troubleshooting.rst]
    1. **Reporting a Bug** \[troubleshooting/troubleshooting.rst]
    1. **Getting Logs** \[troubleshooting/troubleshooting.rst]
1. **Picard won't start** \[troubleshooting/does_not_start.rst]
1. **There is no coverart** \[troubleshooting/no_coverart.rst]
    1. **Picard isn't finding and downloading any cover art** \[troubleshooting/no_coverart.rst]
    1. **Coverart that is saved with the files isn't displayed** \[troubleshooting/no_coverart.rst]
1. **Tags are not updated or saved** \[troubleshooting/missing_tags.rst]
1. **Files are not being saved** \[troubleshooting/not_saving.rst]
1. **Picard just stopped working** \[troubleshooting/stopped_working.rst]
1. **macOS shows the app is damaged** \[troubleshooting/macos_startup_error.rst]

### Part 8 - Appendices

1. **Tags & Variables** \[variables/variables.rst]
    1. **Basic Tags** \[variables/tags_basic.rst]
    1. **Advanced Tags** \[variables/tags_advanced.rst]
    1. **Basic Variables** \[variables/variables_basic.rst]
    1. **Advanced Variables** \[variables/variables_advanced.rst]
    1. **File Variables** \[variables/variables_file.rst]
    1. **Classical Music Tags** \[variables/variables_classical.rst]
    1. **Tags from Plugins** \[variables/variables_plugins.rst]
    1. **Other Information** \[variables/variables_other_information.rst]
1. **Scripting Functions** \[functions/list_by_type.rst]
    1. **Assignment Functions** \[functions/list_by_type.rst]
    1. **Text Functions** \[functions/list_by_type.rst]
    1. **Multi-Value Functions** \[functions/list_by_type.rst]
    1. **Mathematical Functions** \[functions/list_by_type.rst]
    1. **Conditional Functions** \[functions/list_by_type.rst]
    1. **Information Functions** \[functions/list_by_type.rst]
    1. **Loop Functions** \[functions/list_by_type.rst]
    1. **Miscellaneous Functions** \[functions/list_by_type.rst]
1. **Tag Mapping** \[appendices/tag_mapping.rst]
1. **Command Line Options** \[appendices/command_line.rst]

### Part 9 - Index

1. **Index** \[**Auto Generated**]
