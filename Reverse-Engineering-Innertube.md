# Reversing Engineering Innertube — a guide

### Setting up
Here is a list of everything you need to start reverse engineering innertube

* [Ublock origin](https://ublockorigin.com/)
* A Web browser
* an Android Phone or [Android Studio](https://developer.android.com/studio) (optional, but sometimes needed)
* [HTTP Toolkit](https://httptoolkit.com/) (again, optional, but you will need it if you are intercepting the app's HTTP calls)
* [Protobuf decoder](https://protobuf-decoder.netlify.app/)
* [Url Decoder](https://meyerweb.com/eric/tools/dencoder/)

**API platforms**
* [Postman](https://www.postman.com)
* [Insomnia](https://insomnia.rest/)
* [Thunder Client](https://www.thunderclient.com/)

## A basic reverse engineering process
Suppose you want to find the endpoint & the relevant JSON body to retrieve video information.

**Step 1. Start a new Chrome instance with HTTP toolkit**

<img src="https://user-images.githubusercontent.com/56329333/218254103-29ea2bb8-5031-4684-b184-f4036b58d5c8.png" width="800" />

**Step 2. Install Ublock Origin**
This will help remove the trackers & other unnecessary HTTP calls that will make it harder to find the actual relevant HTTP call

**Step 3. Navigate to youtube**

**Step 4. Delete all collected traffic by clicking on the trash can icon** 
<img src="https://user-images.githubusercontent.com/56329333/218254306-468027cd-75e1-40e9-9d50-9a44cb5add50.png" width="800" />

**Step 5. Navigate to a video**

**Step 6. Identify the relevant HTTP request (in this case, it was the /player endpoint. The HTTP request almost always comes from https://www.youtube.com/youtubei and is almost always a POST request)**

<img src="https://user-images.githubusercontent.com/56329333/218254647-34ae6b63-4845-40e5-ab2f-3ee6c5c64c2f.png" width="800" />

**Step 7. Copy the request body into your API testing platform and try to tinker with the request body until you find the behaviour of every field**
<img src="https://user-images.githubusercontent.com/56329333/218254725-92e776b1-a413-44e5-8bd4-c7eb2711eca0.png" width="800" />

**Congratulations, you have reverse-engineered the YouTube API**
<img src="https://user-images.githubusercontent.com/56329333/218254798-7d4696e2-eb1d-4b91-9daf-7c0ec4c7b9e3.png" width="800" />

