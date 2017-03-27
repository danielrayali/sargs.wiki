# Initialization
```
// Initializes and validates the configuration for the arguments provided
// No return value. Can throw.
SARGS_INITIALIZE(argc, argv)
```

# Configuration Options

```
// Tell sargs that a flag is required and requires no value to be specified
// Both flag and alias will be available for lookup once Sargs is initialized
// even if the user only specified one. description is used just for usage
// information. If a value is specified it is stored but ignored.
SARGS_REQUIRED_FLAG(flag, alias, description)

// Tell sargs that a flag is required and does require a value. Same behaviour as
// SARGS_REQUIRED_FLAG
SARGS_REQUIRED_FLAG_VALUE(flag, alias, description)

// Tell sargs that there might be an optional flag that may not have value.
SARGS_OPTIONAL_FLAG(flag, alias, description)

// Tell sargs that there might be an optional flag but it must have a value
SARGS_OPTIONAL_FLAG_VALUE(flag, alias, description)

// Replace the default preamble with a custom one
SARGS_SET_PREAMBLE(preamble)

// Set the epilogue
SARGS_SET_EPILOGUE(epilogue)

// Replace the default flag description string with a custom one
SARGS_SET_FLAG_DESCRIPTION(flag_description)

// Require that at least count non-flags are specified by the user
SARGS_REQUIRE_NONFLAGS(count)

// Disable default -h and --help flags. These will do nothing if specified by
// the user when this is called before SARGS_INITIALIZE()
SARGS_DISABLE_HELP()

// Allow the argument validation to throw std::runtime_errors on the problems
// it finds. Description strings will be provided in the exceptions thrown.
SARGS_VALIDATION_THROWS()
```

# In-Code Accessors

```
// Get a non-flag based on the index it was specified by the user
SARGS_GET_NONFLAG(index)

// Get the value of a flag as an int64_t
SARGS_GET_INT64(flag)

// Get the value of a flag as a std::string
SARGS_GET_STRING(flag)

// Get the value of a flag as a float
SARGS_GET_FLOAT(flag)

// Return a bool of the flag was specified
SARGS_HAS(flag)
```

# Misc

```
// Print the usage to the specified stream
SARGS_PRINT_USAGE(ostream)

// Print the usage to std::cout
SARGS_PRINT_USAGE_TO_COUT()
```