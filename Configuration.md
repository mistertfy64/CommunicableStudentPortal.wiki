## General Information
You can configure most parts of CommunicableStudentPortal in the `configuration.json` file in the root directory of the project.

## Normal Keys

| Key | Data Type | Information |
| --- | --- | --- |
| `port` | `Number` | The port where CommunicableStudentPortal runs on. |
| `name` | `String` | The name to display. It should be your educational institution's name. |
| `topNavigationBarSections` | `Object` | What should appear in the header. |

## "Dangerous" Keys
These keys are not included in the `safeConfiguration` object the pages will use to render.
| Key | Data Type | Information |
| --- | --- | --- |
| `environmentVariablesFileLocation` | `String` | The path to where the `.env` file filled with credentials is. |