# Api
* broken (skipped) tests
* views are too complex

# Frontend
* only a few tests
* mix of CBV and FBV views
* code in templates is duplicated (copy pasted)
* javascript code is mixed in templates
* there is some data traversal code in templates

# Social users
* mostly broken (skipped) tests
* mix of CBV and FBV views
* there is some data traversal code in templates
* signals are used in models
* javascript code is mixed in templates

# Localities
* management commands - specific data migrations (no tests, no documentation)
* javascript code is mixed in templates
* complex code in models -> extract to data api
* using signals to 'connect' complex behavior
* mix of CBV and FBV views
* views contain complex logic