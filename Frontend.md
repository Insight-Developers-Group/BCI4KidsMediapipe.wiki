# Usage
To ensure proper functioning,  place the device in a stable position in a well-lit space, such that your face is in the center of the screen. 

1. Make sure you are in the directory `/BCI4KidsMediapipe/Python_Backend/`
2. Execute the following in the terminal `python MainRunner.py`
3. In a separate terminal navigate to the frontend directory: `/BCI4KidsMediapipe/Frontend/insight/`
4. Run `npm start` to start the frontend.
5. Once the frontend starts, a new tab will be opened. Please allow webcam usage if prompted. 

You should now be able to see a stream from your webcam at the center of the screen, a menu button in the top left, mode switcher in the bottom left, and a help button at the top right corner. Once a valid gesture has been detected, the response cards will be displayed in the bottom right corner. 

### Understanding the Available Modes 
* **Eye Tracking:** If the user has selected Eye tracking mode, a “Yes” response is displayed when the user does an up-down movement of the iris. Similarly, a “No” response is displayed when the user does a left-right movement of the iris. 
* **Face Tracking:** If the user has selected Face tracking, a “Yes” response is displayed when the user smiles into the webcam and a “No” response is displayed when the user frowns. 

### Understanding the Response Card Stack 
The response card stack displays the most recent response at the top. Here, the most recent response was “Yes” and the previous response was a “No”

![image](https://user-images.githubusercontent.com/44617658/164836488-3514d984-5a7c-4c14-ba24-e3a6d2df572a.png)

### Fading of Cards 
The system waits 5 seconds from when the last response was displayed. If no valid gesture has been detected, the card at the top will fade, as shown below:

![image](https://user-images.githubusercontent.com/44617658/164836505-34e06c4e-d322-45b5-b2d3-a22f47374ae2.png)

### Waiting state
After 5 seconds from when the top card faded, if there is still no gesture detected, the top card is replaced with a waiting card as shown below. This means that the system is waiting for a gesture from the user. Once a valid gesture has been detected, the top card changes to a “Yes” or a “No” card. 

![image](https://user-images.githubusercontent.com/44617658/164836513-b82a6b6f-f538-4682-8117-c4e9dc9843bb.png)

### The Menu 
The menu has the accessibility settings for the application:
* **About:** Displays information about the application and the developer team. 
* **Flip Response Card:** Flips the location of the response card stack from bottom right (default) to bottom left and vice versa. 
* **Enable colorblind mode:** Changes the color of the response cards to accommodate our colorblinded users. 
* **Darken card text:** Changes the color of the card text from white to black.

![image](https://user-images.githubusercontent.com/44617658/164836537-227e64ec-92e2-4fab-93a0-f0d497dbd74b.png)

### Help 
Clicking on the help icon at the top right corner, displays information to help new users. 


# About the Code

## Components
### AboutMenu
Opening from the “About” item in the primary menu, this component displays a modal for showing information about our team and the group at BCI4Kids. The menu contains a logo for the page along with a title, a button to close the page, and a large content section with the relevant information. Users can also choose to close the menu by clicking anywhere on their screen in the darkened background outside of the menu.

### Card
The Card component handles the display of individual cards. A card can take in many different props to influence how it is shown on screen including the `order` which determines whether a card is shown as the first (newest) or second (older) in the stack and the `cardClass` to determine the type of card displayed (can be any of: `card_no` for a “no” card, `card_yes` for a “yes” card, `card_waiting` for a “waiting” card, or `card_none` to display no card on the screen). Several other props can be applied to the card as alternate options that users can select, these are `faded` which applies to the first card only and will slightly reduce the card’s opacity to indicate that time has passed since a response has been received, `colorBlindMode` which will change the background gradient of the card to a corresponding alternate colour for the `cardClass` chosen, and `darkTextMode` which will turn the colour of the text or waiting dots on the card black rather than the default of white.

### CardStack
The CardStack component handles the logic for determining which cards to display on the screen. Whenever the response variable, located in the App.js state, is updated, this component will update the first and second cards shown to their new values and start a timer for fading out and ultimately replacing the first card with a waiting card. There are two constants in this class that can be tuned to change the fading-out functionality for the first card, `FADE_DELAY` will determine the amount of time (in ms) before the card changes to 90% opacity while `WAITING_DELAY` will determine the amount of time after the card has faded out before a waiting card will be placed as the first card, moving down the previous response that had been received. Another option handled by this class is the ability to flip the location of the card stack on screen. This option can be toggled from the variable `flipCardsMode` located in the App.js state.

### ErrorResponse
The ErrorResponse component will take error messages (received from the `message` variable in the App.js state) and display a corresponding banner on the user’s screen to notify them about any issues that are being caused either by the backend server connection or from user error. If no error message is currently received, then the error response banner will not be shown. Labels for different errors shown on screen will display text that is more user readable to users than the more intimidating error messages themselves in hopes of making the application more approachable and child-friendly.

### HelpButton
The HelpButton component simply acts as a toggle button on a user’s screen to allow them to open and close the HelpMenu detailed below.

### HelpMenu
Opening from the HelpButton in the top-right corner of the screen, this component displays a modal for showing information about how to use the application for new users. The menu contains a logo for the page along with a title, a button to close the page, and a large content section with the relevant information. Users can also choose to close the menu by clicking anywhere on their screen in the darkened background outside of the menu.

### MenuButton
The MenuButton component acts as the primary menu of the application. By default, this menu will be closed and will show only a circular button with a hamburger menu icon, but when clicked, the full menu will be displayed. This menu can be closed by clicking the “x” icon at the top-left. When open, the menu contains the InSight logo together with several menu options that users can select. These items allow users to select the following options:
* **About:** This option will open the “about” menu as detailed above.
* **Flip Response Card Locations:** This option will toggle the response card stack between its initial location at the bottom-right of the screen and a secondary location at the bottom-left of the screen. The mode switcher and labels will also become mirrored on the opposite side of the screen.
* **Enable Colorblind Mode:** This option will toggle the response cards backgrounds to display corresponding colorblind-friendly colours. “Yes” cards will turn from their initial green into yellow, “No” cards will turn from red to purple, and waiting cards will turn from a darker blue to a lighter teal for more contrast with the other possible cards.
* **Darken Card Text:** This option will toggle the color of the text or waiting dots on response cards between the default white and a more readable black.

### ModeSwitcher
The ModeSwitcher component displays two buttons for switching the user’s current tracking type and a label indicating the current mode. Located in the bottom-left of the screen by default, the mode switcher has one button for choosing the “Iris Tracking” state and another for choosing the “Face Tracking” state with iris tracking chosen by default. Clicking on the button for the currently selected state will do nothing and clicking on the other button to switch state will change the label text as well as change the colors for the background and icon of the selected state ‘s button to white/dark-grey and vice-versa for the unselected state’s button.

### SampleClient
The SampleClient component is not displayed on screen and instead serves to handle the socket connection with our backend server. The socket is initially created only once in App.js and will be passed to this component as a prop. The SampleClient itself will handle receiving responses from the websocket and passing them to the global app state for use by other components as well as sending images and their corresponding types through the socket for processing by the server. More information about our use of websockets is detailed below.

### VideoDisplay
The VideoDisplay component handles both displaying the user’s webcam feed on the screen as well as capturing images from the webcam to be sent to the backend server. This component makes use of the `react-webcam` package in order to more easily display video on screen as well as to simplify the process of taking captures of the feed to be saved. The rate at which frames are captured and saved to the `imageStack` buffer (located in App.js state) can be changed by modifying the `FRAME_RATE` constant to the desired value (calculated as ms per frame).


## Socket Connection
For our socket connection on the frontend we are using the built-in javascript WebSocket object. This allows us to create a secure connection with the backend server and lets us send image data at a very high rate as well as receive responses right once they have been determined. Websocket connections from the frontend are only created once when loading the page. From the VideoDisplay component, images from the user’s webcam are continuously recorded and saved to a buffer where they are then also continuously sent through the websocket in the SampleClient component along with the tracking type the user has selected. On the receiving end, responses from the server are determined to either be one of a “yes”, “no”, or “neutral” state where the response cards will be correspondingly updated, or an error message upon which an error banner will be displayed indicating the issue that is being faced.