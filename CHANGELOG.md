# Changelog

All notable changes to the WindowsMeetingSDK are documented here.
Format based on [Keep a Changelog](https://keepachangelog.com/).

## [1.3.29] - 2026-12-15 (build 26.12.11.197)

### Changes / Fixes
- No changes, increment version to match other platform SDKs

## [1.3.27] - 2026-12-11 (build 26.12.11.197)

### Changes / Fixes
- Fix potential heap corruption in audio and video libraries

## [1.3.26] - 2026-11-24

### Changes / Fixes
- No changes, increment version to match other platform SDKs

## [1.3.25] - 2026-07-19

### Changes / Fixes
- Fix long delay before local and remote video appear
- Fix camera LED flickering when joining a meeting
- Fix reversed PTZ fast pan direction on the Minnray UV510A camera

## [1.3.24] - 2026-06-15

### Changes / Fixes
- Fix intermittent crash during joining meeting
- Fix issue with black preview feed

## [1.3.23] - 2026-06-11

### Changes / Fixes
- Fix intermittent crash during frame publishing caused by resizing video (camera resolution)
- Fix intermittent crash during device list fetching

## [1.3.22] - 2026-06-05

### Changes / Fixes
- Updated JSON serialization and deserialization for ModeratorSDK
- Update for Windows cameras to use native types for proper supported formats retrieval
- Minor bug fixed during moderator control commands execution

## [1.3.21] - 2026-05-12

### Changes / Fixes
- Enhanced frame handling performance within the underlying video library and optimized SDK publishing

## [1.3.20] - 2026-04-01

### Changes / Fixes
- PTZ Control and info enhancements, to support better remote and local control

## [1.3.19.1] - 2026-03-17

### Changes / Fixes
- Added sanity checks and memory alignment for in memory sharing feature.
- Fixed returned frame size for in memory sharing feature

## [1.3.19] - 2026-03-10

### Changes / Fixes
- Fixed in memory sharing crashing and RGB sharing support

## [1.3.18.1] - 2026-02-25

### Changes / Fixes
- Fixed issue with ModeratorSDK commands publishing to meeting
- Fixed issue with missing setUserAgent implementation linkage error
- Fixed issue with incorrect moderator response object validation
- Renamed `onModeratorRequestResponse` to `onModeratorRequestStatus` in
  ModeratorSDKDelegate to match other platforms

## [1.3.18] - 2025-11-25

### Changes / Fixes
- FFmpeg version upgrade to 8.0

## [1.3.17] - 2025-10-14

### Changes / Fixes
- Fixed crash in underlying video library
- Provide a new API for in-memory clients to SDK sharing capabilities.
- Updated handling of uncaught exception, to generate minidump instead of dumping stacktrace
- Provide API to set userAgent from client side for internal https requests

## [1.3.16] - 2025-08-24

### Changes / Fixes
- Added mute / unmute callback for local participant
- Added moderator disabled device callback
- Updated Moderator SDK to work in request - response mode to avoid waiting for response from client
- Updated Moderator SDK to send request status instead of failure only
- BREAKING: participantAmplitudeChanged is no longer sent when local user got microphone enabled / disabled
- BREAKING: ModeratorSDK delegate no longer uses callbacks for onRequest
  methods. Instead `requestId` is passed to client and should be used later with
  sendModeratorResponse

## [1.3.15] - 2025-07-17

### Changes / Fixes
- Fix high memory usage when reported resolution is negative
- Fix GETROOT timeout that occurs after system suspend and resume

## [1.3.14] - 2025-07-11

### Changes / Fixes
- Added `participantAmplitudeChanged` notification when local participant is muted / unmuted
- Added `deviceListUpdated` notification when local participant is muted / unmuted
- Fixed check if local participant is moderator
- Fixed issue with moderator requests not being processed
- Fixed loss, jitter and network bars values for network conditions update

## [1.3.13] - 2025-05-12

### Changes / Fixes
- Fixed issue with incorrect capturing of area which resulted in truncated image.

## [1.3.12] - 2025-04-24

### Changes / Fixes
- Fixed crash during update of capturing area of current window

## [1.3.11] - 2025-04-22

### Changes / Fixes
- Moderator SDK commands support for Windows devices

## [1.3.10] - 2025-03-26

### Changes / Fixes
- Fix crash during joining call second time
- Fix crash during network conditions processing
- Update SDK to return capture cards as video devices
- Enhance NAT traversal logging in audio and video libraries
- Update SDK logging to close file on name change

## [1.3.9] - 2025-01-31

### Changes / Fixes
- Ability to perform screen sharing of particular area of current process window

## [1.3.7] - 2025-01-10

### Changes / Fixes
- Fix missing `streamId` for `AudioStreamCondition`

## [1.3.6] - 2025-01-08

### Changes / Fixes
- Update logging to open file once and flush content after full log message has been written to filestream

## [1.3.5] - 2024-12-12

### Changes / Fixes
- Updated Audio and Video library dependencies
- Crash fix during timezone reading on Windows 10 1809
- Corrected Network Stats types and added streamId
- Added configuration capability to Audio and Video

## [1.3.3] - 2024-11-28

### Changes / Fixes
- Improvements to WebSocket handling
- Fix for local PTZ camera control
- Fix for device info updates during join to meeting
- Relative zoom instead of absolute for CAM520

## [1.3.2] - 2024-11-05

### API Changes
Added new callbacks for audio and video network conditions.

```cpp
public void audioConditionUpdate(const AudioStatistic& ac);
public void videoConditionUpdate(const VideoStatistics& vc);
```

Added dedicated objects for conditions data:

`AudioStatistic` – represents general audio network condition and contains data for audio
streams

`AudioStreamStatistic` - represents audio stream specific network conditions

`VideoStatistic` - represents general video network condition and contains data for video
streams

`VideoStreamStatistic` - represents video stream specific network conditions

### Changes / Fixes
Updated packaging of Meeting SDK, now the folder structure is changed to:

`bin` – Dynamic libraries with PDBs for CoreMeeting and MeetingSDK.

`include` – include files needed for library

`lib` – Link library for compile time linkage

`models` – tflite models for SDK usage

Updates to Visionable types, that are used instead of regular STL objects. All
array types are now using template type `ObjectsArray<T>` for common
manipulations with array data. Only `WindowInfo`, `VideoStreamStatistics` and
`AudioStreamStatistic` are available for use.

## [1.3.1] - 2024-10-18

### Changes / Fixes
- Minor fixes to ImageCapture/FileCaptureDevice functionality introduced in v1.3 release
- Retrofit all SDK APIs to use standard “C” data types instead of C++/STL types.
  Precise documentation of these changes will be provided in a future set of release notes.

## [1.3.0] - 2024-10-03

### API Changes
Added APIs to allow for an “Image Capture” device. This is a device that the
application “creates” with an API call by specifying a directory to which image
files can be written to (via a new API call) and from which the underlying video
engine can read image files to be sent up into a meeting.

```cpp
int enableImageCaptureDevice(std::string& displayName, std::string& directory,
std::string& mode)
```

Asks the SDK to create a new image device. The `displayName` parameter is the
name that will appear in the corresponding `VideoInfo siteName` field for this
stream. The `directory` parameter is an absolute path to a directory on the
local device that can be written to. This absolute path **must** contain a
trailing directory separator. The `mode` parameter is a screen sharing mode to
be used for this stream (such as “BEST SCREEN”).

Returns an integer ID to be used with other API calls that need to reference
this device. Successful execution of this API call will generate an immediate
`participantVideoAdded` callback for this user in all applications connected to
the meeting.

```cpp
bool disableImageCaptureDevice(int deviceId);
```

Disables a previously created image capture device. The `deviceId` parameter is
the identifier returned by the corresponding call to `enableImageCaptureDevice`
(which created this capture device). Returns a `boolean` indicating whether or
not the call was successful.

```cpp
bool imageCaptureDevicePutImage(int deviceId, const uint8_t *yuv420p_ptr, int width, int height, int size);
```

Send a YUV420P image into the meeting for the specified device. The `deviceId`
parameter is the identifier returned by the call to `enableImageCaptureDevice`
the application used to create the capture device being used. The yuv420p_ptr
parameter is a pointer to a memory block containing an unpadded YUV420P image.
The `width` and `height` parameters are the width and height of the image,
respectively. The size parameter is the size of the memory block being passed
in.

Returns a Boolean indicating whether or not the image was successfully received.
This call will immediately write the data in the memory block passed to a file
in the directory specified when creating the corresponding capture device. Once
the call is complete, you are free to delete the memory block.

### Changes / Fixes
- Miscellaneous improvements to audio/video engine

## [1.2.6] - 2024-09-06

### Changes / Fixes
- Fixed memory leak related to incoming JSON messages from the Visionable RTN service

## [1.2.5] - 2024-08-30

### Changes / Fixes
- Fixed issue that was keeping the SDK from properly updating the RTN with
  correct information for the current encoding for active video streams.

## [1.2.4] - 2024-08-27

### Changes / Fixes
- Fixed additional bug that could cause the SDK to crash when exiting a meeting

## [1.2.3] - 2024-08-26

### Changes / Fixes
- Fixed bug that mistakenly allowed H.261 as a video send resolution option.

## [1.2.2] - 2024-08-21

### Changes / Fixes
- Fixed bug that could cause a crash when exiting a meeting using a server that
  supports RTN/web socket connection.
- Further fixes to reporting accuracies of network quality for all participants

## [1.2.1] - 2024-08-20

### Changes / Fixes
- Fixed a bug that was preventing the ModeratorSDK::sendPTZCommand API call from
  routing the command locally when the camera in question is owned by the local
  user.
- Miscellaneous fixes in underlying audio/video engines.
- More accurate reporting of network quality for all participants

## [1.2] - 2024-08-10

### Changes / Fixes
- Fixed bug that caused occasional crashes when exiting a meeting or ending a
  preview when joining a meeting.
- Fixed a bug that caused some screen shares to not be displayed properly (no
  frames rendered)

## [1.1.2] - 2024-08-04

### Changes / Fixes
- Fixed minor bug where the RTN service was not being updated of changes to the
  user’s device status when the user changed the “Allow Remote PTZ Control”
  setting while in a meeting.

## [1.1.1] - 2024-07-31

### Changes / Fixes
- Fixed crash that could occur when the application implemented a
  `participantNetworkQuality` delegate method that attempts to access fields in
  a `Participant` object.

## [1.1] - 2024-07-23

### Changes / Fixes
- Fixed problem with preview frames not working.
- Fixed problem where MeetingSDKDelegate methods were not being called.
- Completed functionality that detects when USB devices are added/removed and the notifies the RTN service.
- Miscellaneous fixes to underlying audio/video engines.

## [1.0.3] - 2024-07-22

### Changes / Fixes
- Fixed crash problems encountered when joining meetings. These were caused (in
  general) when attempting to establish a web socket connection to the RTN
  service and some failure occurred. Crashes should be resolved, and if there
  are any exceptions thrown they should now be logged.
- Miscellaneous fixes to underlying audio/video engines.

### Known Issues
- Preview functionality may not be working on some systems

## [1.0.2] - 2024-07-03

### Changes / Fixes
- Fixed a bug that prevented the `ModeratorSDK::sendPTZCommand()` from
  functioning properly when remote PTZ commands are allowed.
- Fixed a generic problem with sending JSON payloads to the RTN service

## [1.0.1] - 2024-07-02

### API Changes
- Added `const` qualifiers to the accessor methods in all data structure types.
  This allows them to be used properly with the data structures passed as
  `const` to delegate methods.
- Added default constructors for AudioInfo and `Participant` objects.

### Changes / Fixes
- Fixed a crash that resulted when attempting to enable a video preview.
