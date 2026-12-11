# Door access check in iOS

Here is a iOS project in Swift that handles this case. Opens an access-controlled door for enrolled staff.

Reader captures, the on-site service matches against the enrolled list, and the controller gets a yes or no.

The matching runs in the FaceOnLive SDK, so the images stay on your own device or server.

## Quick start

1. Make a new iOS app in Xcode and copy the Swift files in.
2. Add `facerecognitionsdk.framework` to the target as Embed & Sign.
3. Fill in the license in `Check.swift` and run on an iPhone.

## Files

- `Check.swift`

## Gotchas

The engine calls are slow enough that they should never run on the main queue.

Not production code. Review the thresholds before you ship anything.
