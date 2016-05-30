Overview of the testing scheme used before making a new release of the Android CONNECT Sdk. To be updated as new tests are added or old ones found superfluous.

## Instruction scenarios
1. Old sdk, old instructions -> this is already tested
1. Old sdk, new instructions -> must work, but possibly with fallbacks used
1. New sdk, old instructions -> must work, but possibly with fallbacks used
1. New sdk, new instructions -> must work

## Devices
1. Moto G 3rd Gen @ Android version 6.0.1
1. Lenovo A316i @ Android 4.2.2
1. Galaxy J7 @ Android version 5.1.1

## Sim cards
1. Norwegian one, from Dipper
1. X with HE enabled

## Tests
1. Sign in with HE -> signed in
1. Sign in using autofill -> signed in
1. Sign in manually -> signed in
1. Accepting sms permissions -> autofill sms
1. Denying sms permissions -> no autofill of sms
1. Denying app permissions after authentication -> close sign in flow
1. Sign in then restart app -> still signed in
1. Sign out then restart app -> still signed out
1. Aborting sign in mid process, then restarting and completing it -> signed in
1. Switch back and forth between sms app to get code -> signed in