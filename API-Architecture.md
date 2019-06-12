# Boiler Plate Design:

- The design contains `/src/` which contains all the necessary files for the boilerplate, and this folder contains directories like constants, containers & libraries.
- `src/api.js` file is the main app our runner looks for fetching all the necessary configurations & list of API(s) details.
- `src/constants/` folder is the main folder where the project's source configurations are located.
- `src/containers/` folder keeps containers, meaning all of the APIs.
- `src/libraries/` folder will have all the helper modules & store details files.

# Folder Structure:

```sh
└── src
  ├── constants
  │   └── index.js
  ├── containers
  │   └── employee (sample)
  │   		├── index.js (sample)
  │   		├── list.js (sample)
  │   		└── single.js (sample)
  ├── libraries
  │   └── store.js
  └── libraries
```

# Getting to know more about the folders / files:

Based on API Object Model, meaning it is based on API by API test execution & therefore we have divided things into sub-folders for easy test management.

- **src/api.js:**

	- The API needs two details to execute the tests
		- **domains**
		- **apis**
	
- **src/containers/<some-api>.js:**

	