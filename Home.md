Welcome to the TravelBuddy wiki. Here you will learn how to build and use our app. Enjoy!
To start, clone this GitHub repository. Once you've cloned it, navigate to the backend folder. There is a file named '.env.test'.
 
<img width="350" alt="Screenshot 2024-03-14 at 7 11 57 PM" src="https://github.com/RandomY-2/CS130/assets/32949625/83ba7391-90c8-4f49-946e-a1d5385bc384">

Edit this file with your own port number. From here, the port number used will be 8000, but you can substitute it for whichever port you choose. You need to create a firebase project and get a Google Cloud (GCP) Client account and get a key as well as an Open AI key. Populate these in the file and rename it '.env'. Then open a terminal in the backend folder and run 'npm install' to install the Node.js dependencies (if needed). Run the command 'npm start' to start the backend server. Then open up a new terminal and run 'brew install ngrok' to install ngrok (if not already installed). It is a tool that creates secure tunnels to localhost, allowing you to run the application on your phone. Then run 'ngrok http http://localhost:8000'. The first time you may see signup instructions. If so, follow them. Then create a file named 'consts.js' in the frontend folder. In this file export the forwarding address (add '/api' to the end of it). In a third terminal, navigate to the frontend folder and run 'npm install' to install the Node.js dependencies (if needed). Then run the command 'npx expo start --tunnel', which will generate a QR code. If running it for the first time it may ask you to signup/login to your Expo account. Scan that QR code on your phone with the Expo Go app installed. This will open the app on your phone.

<img src="https://github.com/RandomY-2/CS130/assets/32949625/ddc69f28-036b-4050-8a8f-4e3f237c4c80" width="350">

The first screen you will be greeted with a login screen. If this is your first time, you can navigate to the sign up screen by clicking 'Sign Up!' at the bottom. 

<img src="https://github.com/RandomY-2/CS130/assets/32949625/dff906d9-40e9-41bb-a512-78926a44df3c" width="350">

Sign up with your name, email and password. This will log you in automatically. Then, it will ask to use your location, which will help verify the photos you upload/take later. The default is the upload photo page. This can be confirmed by the fact that its icon (the camera) is green in the bottom bar.

<img src="https://github.com/RandomY-2/CS130/assets/32949625/cff7dccc-84c1-421a-a7a1-15bfb0a79db9" width="350">

Tap to upload a landmark photo. You will have the option to either take a photo or upload one.

<img src="https://github.com/RandomY-2/CS130/assets/32949625/7f46f329-f548-441a-aebc-976f1d7c779f" width="350">

Then a page with the name of the landmark at the top, the photo you uploaded, number of stars the community has given it, and a chat with the AI.

<img src="https://github.com/RandomY-2/CS130/assets/32949625/1972ba3e-a6df-4e60-915a-16a4de760f99" width="350">


<img src="https://github.com/RandomY-2/CS130/assets/32949625/bb31479d-5521-45ce-9d1d-f9806a2469aa" width="350">




<img src="https://github.com/RandomY-2/CS130/assets/32949625/dc187f56-6e49-42ba-9b59-87b58e30e8f3" width="350">

<img src="https://github.com/RandomY-2/CS130/assets/32949625/b85a5329-cb7f-4aae-9b9b-be66fb6462b9" width="350">

<img src="https://github.com/RandomY-2/CS130/assets/32949625/27b3b22b-3498-4a20-bd89-23d3ddf455d7" width="350">

<img src="https://github.com/RandomY-2/CS130/assets/32949625/910cab1f-687d-42ae-8f30-fb2847227f51" width="350">

<img src="https://github.com/RandomY-2/CS130/assets/32949625/2b26a300-e375-4ec2-9d74-bc0da256914d" width="350">

<img src="https://github.com/RandomY-2/CS130/assets/32949625/c4563f21-98e1-4040-b70d-764759c713ab" width="350">



<img src="https://github.com/RandomY-2/CS130/assets/32949625/ec23f2c8-1ff8-49c8-9e3d-35d6ee55f6b8" width="350">

<img src="https://github.com/RandomY-2/CS130/assets/32949625/36e0320c-d66e-4402-af7f-b971959d204b" width="350">

<img src="https://github.com/RandomY-2/CS130/assets/32949625/f46a6373-e876-40eb-b818-682af110b47d" width="350">








It will bring you back to the upload photo page. You can click the profile icon in the top right to see your profile. The default profile picture will be shown.

If you want to, you can upload a new profile picture by clicking it. You will have the choice to take a photo or upload one.


You can also change your name.

You may also sign out. This will bring you back to the login page. Once we're logged in again, we can navigate to the nearby points of interest page by hitting the search icon on the bottom tab. After it's done loading, it will display a number of locations close to you with their names and pictures. It also displays the number of stars the community has given it.


The third page is the forum page, which is indicated in the bottom bar with the messaging icon. If you haven't uploaded a photo, it will be empty since you don't have access to any forums.

Once you have though, it will show you the points of interest that you have access to the forums for. It shows the name, picture, and the community's rating. 

If you click on one of them, the forum will open up where you can view other users' forum posts, write your own, and rate the point of interest.

After logging on to a different account, I can see the post I made from the other account and I can add my own by typing in the text box and hitting send. It also shows the name of the user and the time they wrote it.

<img src="https://github.com/RandomY-2/CS130/assets/32949625/99f57056-8be3-40ba-8260-d86dae4dcbe1" width="350">

This has been the TravelBuddy wiki. We hope you enjoyed using our app!This has been the TravelBuddy wiki. We hope you enjoyed using our app!