## For Web

- Creates a boilerplate for testing framework Webdriver I/O.
- Adds configuration for;
	- browser-stack, browser-stack local, and local 
	- browser type like chrome and gecko (firefox) for now
	- mode type like head or headless
- Runs your tests using simple command and arguements.
- Meanwhile under the hood it takes care of running drivers, WDIO conf, etc.
- Creates a new session folder for everytime you run your test cases, so in this way you can keep all the track record for that single test in one place.
- Generates the screen record and screen shots, and stores them into the session folder.

## For API

- Creates a boilerplate for testing framework we use internally.
- Adds the request class internally while running.
- No extra configuration or packages required to run the basic version.
- Easy to write API containers with list of [indexes](https://github.com/GeekyAnts/ga-wdio/wiki/API-Architecture#srccontainersyour-api-namejs).
- Creates an awesome CLI report for you with details like status code & message, and shows list of expected headers/body those were not found in the API response.