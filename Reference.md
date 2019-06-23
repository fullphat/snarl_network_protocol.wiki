
# Status Codes

```C#
public enum StatusCodes : int
{
    Success = 0,
    NotInitialised = 100,           // R5: object not initialised
    Failed = 101,                    // miscellaneous failure
    UnknownCommand = 102,           // specified command not recognised
    TimedOut = 103,
    BadSocket = 106,                // invalid socket (or some other socket-related error)
    BadPacket = 107,                // badly formed request
    BadRequest = 107,               // note different name, same number...
    InvalidArg = 108,               // R2.4B4: arg supplied was invalid
    ArgMissing = 109,               // required argument missing
    ServerError = 110,              // inner gubbins
    SchemeNotFound = 111,          // for redirects/services
    NotImplemented = 112,                  // R5.0
    NotSupported = 113,                     // requested operation is not supported
    AccessDenied = 121,                    // 
    UnknownHost = 122,                     // R5.0
    ConnectionFailed = 123,                // R5.0
    ConnectionRefused = 124,               // R5.0
    ConnectionTimedOut = 125,              // R5.0
    ReplyTimedOut = 126,                   // R5.0
    InvalidHeader = 130,                   // general problem with header
    UnsupportedVersion = 131,              // requested SNP version is not supported
    NoActionsProvided = 132,               // empty request
    UnsupportedEncryption = 133,           // requested encryption type is not supported
    UnsupportedHashing = 134,              // requested message hashing type is not supported
    HashTypeMismatch = 135,                // something was wrong with salt or key hash
    UnsupportedProtocol = 136,
    AuthorisationError = 137,              // password provided when none needed or no password provided when one needed
    NotRunning = 201,             // Snarl handling window not found
    NotRegistered = 202,
    AlreadyExists = 204,
    EventMuted = 205,
    EventNotFound = 206,
    NotificationNotFound = 207,
    AuthenticationFailure = 211,        // password mismatch
    OldDiscarded = 212,                 // discarded for some reason, e.g. foreground app match
    NotSubscribed = 213,                // 2.4.2 DR3: subscriber not found
    AlreadySubscribed = 214,            //
    NotFound = 215,                     // re-purposed to be generic 
    OldUserAway = 216,                  // user is away, was logged as missed
    RequestTypeConflict = 217,          // for libraries to use to indicate a request/metadata conflict
    NotAllowed = 218,                   // for transports to indicate a request conflict
    Created = 252,                          // something was created as a result of the request
    Updated = 253,                          // something was updated as a result of the request
    NothingToDo = 254,                      // there was no need to take an action as a result of the request
    Scheduled = 255,                        // notification was queued for processing at a later time
    CoalescedExisting = 256,                // already displaying a notification from the same app and event
    Logged = 257,                           // the master 'log only' switch is enabled - notification was written to log only
    OsdNotRunning = 258,                    // notification couldn't be display because OSD is not running
    LoggedAsMissed = 259,                   // not displayed, but logged as missed
    WasDiscarded = 260,                     // user asked for notification to be discarded
}
```
