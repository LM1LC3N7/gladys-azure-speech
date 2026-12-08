# Third-party notices

## Gladys integration SDK

`@gladysassistant/integration-sdk` (Apache-2.0) is installed from npm and
shipped in the Docker image under `node_modules/` with its own license file.

## Microsoft Azure Speech

No Microsoft code is used: the integration calls the public Azure Speech REST API
(`learn.microsoft.com/azure/ai-services/speech-service/rest-text-to-speech`)
with Node's built-in `fetch`. The voice and region lists of `src/constants.js`
follow the public Azure Speech documentation.

Azure and its logo are trademarks of Microsoft Corporation. This integration is unofficial and is not affiliated with, endorsed or sponsored by Microsoft Corporation.
