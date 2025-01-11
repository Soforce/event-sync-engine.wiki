Test Cases for the Event Sync Engine.

## Receive and process an independent event
## Receive and process an master event first, then process the dependent or relyon event second
## Receive the dependent event first, then receive the master event
## Receive the duplicate event 
## Receive the out-of-date event
## Receive the ignorable event
## Retry an event with dependent event on it (triggering the too many Queueable (2) exception)
## Auto-retry event because of the record lock issues
## Manual-retry