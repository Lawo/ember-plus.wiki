# General

This schema is intended to provide a standard way for an _Ember+_ provider to publish data for analog line outputs.

# Changes

## Version 1.0

Initial schema definition.

# Identifier

The identifier of this schema is `com.lawo.emberplus.lineout.v<VERSIONMAJOR>.<VERSIONMINOR>`  
The current major version is: `1`  
The current minor version is: `0`  

A consumer implementing this schema may expect that future versions of this schema are backwards compatible to the one it implements if the major version number is unchanged and the minor version number is greater than the one it implements. Changes to the major version number must be considered breaking changes.

# Scope

This schema defines the layout of an _Ember+_ node, defining the parameters it must contain as direct children.

# Rules

An _Ember+_ node that implements this schema **MUST** contain the following parameters:

1.  **Name:** `Gain`  
    **Type:** REAL  
    **Access:** Read Only or Read / Write  
    The actual analog gain in dB without any offsets caused by other factors. If this parameter is not controllable per signal the global, possibly fixed gain must be reported here in Read Only mode. If this parameter is controllable per signal and thus writable the `Minimum` and `Maximum` attributes must be specified.
