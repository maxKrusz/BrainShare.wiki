# BrainShare Developer's Documentation
## Table Of Contents
### Introduction:
BrainShare is an educational social media application with integrated AI capabilities. This documentation aims to serve as a guide for developers and users to understand the key components and features of BrainShare, and the overall architecture and technologies used.
#### FrontEnd:
For the frontend of BrainShare, we utilized [Thunkable](https://docs.thunkable.com/) as our UI design tool, which is a no-code app builder that generate React Native code while allowing developers to seamlessly integrate UI elements with functionality. By utilizing block-coding, we are able to send/retrieve information to/from our backend [FireBase RTDB](https://firebase.google.com/docs), to facilitate data interchange in real time.
**Components of the FrontEnd**
BrainShare's FrontEnd can be organized into several key components, "Text Input", "Send Button", "Back Button", "Incoming/Outgoing Labels".

The **Text Input** serves as the user interface element where users can compose and input text messages for their conversations. Upon pressing the Send Button, the text entered into the Text Input will be transmitted to the Firebase backend, ensuring the input is not an empty string. Notably, the vertical position (y value) of the Text Input adjusts dynamically based on the length of the messages displayed on screen.

The **Send Button**, when activated, transmits the content of the Text Input to the Firebase backend, provided the input is not an empty string. Additionally, the vertical position of the Send Button dynamically adjusts based on the length of the messages currently visible on the screen.

The **Back Button**, when clicked, facilitates navigation back to the profile screen. Similar to other elements, its vertical position adjusts dynamically based on the length of the displayed messages.

The **Incoming/Outgoing Labels** serve as visual representations of received and sent messages by the current user. Emulating the appearance of speech bubbles in typical texting apps, these labels display text sourced from the Firebase backend, whether loaded in, updated, or sent. Their dynamic sizing and positioning are designed to accommodate the content they display while avoiding overlap, ensuring optimal visibility.

### Getting Started:

### User Authentication:

### Friend Management:

### Messaging System:

### AI Messaging Tool:

### Educational Image Upload:

### API Reference:

### Bugs & Troubleshooting:

### Version History:

