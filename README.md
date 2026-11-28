# GPT-Assisted Smart Home Prototype

An early experiment combining OpenAI's Assistants API, a Streamlit interface and the Tuya IoT Cloud to explore natural-language interaction with smart lighting.

## Repository contents

- [smartHome.py](smartHome.py): conversational application and function dispatch.
- [Tuya.py](Tuya.py): integrations for light status, switching, brightness and colour temperature.

The prototype uses Python, Streamlit, the OpenAI Python client, Tuya's Python SDK and other supporting libraries. It imports a local `credential` module that is not included in the repository.

## Project status

This is a historical December 2023 prototype. Its API integrations need review against current service versions before it can be used again. Keep keys and device credentials in local configuration, never in version control. Review any device-control action on test hardware before connecting real equipment.

See also [Multimode Smart Light](https://github.com/chaudharysk/Multimode-Smart-Light).
