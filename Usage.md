# Creator Command:

```sh
ga-wdio create --help
# Usage: create [options]

# Creates the boilerplate in the present directory

# Options:
#  -h, --help  output usage information

# Examples:
#  ga-wdio create
```

# Run Command:

## For Web:

```sh
ga-wdio run:web --help
# Usage: run [options]

# Runs the testing scripts with the options / stacks specified

# Options:
#  -s, --stack <local> <browser-stack> <browser-stack-local>  runs your tests on the local system or browser-stack (default: "local")
#  -b, --browser <chrome> <firefox>                           web browser [chrome or firefox] (default: "chrome")
#  -m, --mode [headless]                                      sets the mode to the run web-browser, this feature is applicable only with local stack (default: "head")
#  -h, --help                                                 output usage information

# Examples:
#  ga-wdio run . 							# Imp Note: This command will set all the default values
#  ga-wdio run --stack=local --browser=chrome --mode=headless
#  ga-wdio run --stack=browser-stack --browser=firefox
```

## For API:

```sh
ga-wdio run:api --help
# Usage: run:api [options]

# [For API] Runs the testing scripts with the options specified

# Options:
#   -h, --help  output usage information

# Examples:
#   ga-wdio run:api
```

## For iOS Mobile:

```sh
ga-wdio run:ios --help
# Usage: run:ios [options]

# [For Mobile] Runs the testing scripts on iOS platform

# Options:
#  -b, --browser <true>                               enables the mobile's browser testing (default: "false")
#  -s, --stack <browser-stack>                        runs your tests on environments like browser-stack or local simulator (default: "local")
#  -u, --udid <XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX>  simulator's Device ID
#  -n, --deviceName <iPhone Xr>                       simulator's Device Name
#  -p, --platformVersion <12.2>                       simulator's Platform Version
#  -h, --help                                         output usage information

# Examples:
#   ga-wdio run:ios # Imp Note: This command will set all the default values
#   ga-wdio run:ios --browser=true
#   ga-wdio run:ios --stack=browser-stack
```

## For Android Mobile:

```sh
# ga-wdio run:android --help
# Usage: run:android [options]

# [For Mobile] Runs the testing scripts on Android platform

# Options:
#   -b, --browser <true>         enables the mobile's browser testing (default: "false")
#   -s, --stack <browser-stack>  runs your tests on environments like browser-stack or local simulator (default: "local")
#   -h, --help                   output usage information

# Examples:
#   ga-wdio run:android # Imp Note: This command will set all the default values
#   ga-wdio run:android --browser=true
#   ga-wdio run:android --stack=browser-stack
```