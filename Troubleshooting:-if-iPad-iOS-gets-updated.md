If iOS version on the iPad is upgraded to a newer version than the app is used to:

- Pull the touchable-display code into xCode on a dev machine
- Update the build targets to whatever iOS version the iPad is using
- Commit whatever code changes are made to get on the current iOS version (assuming everything works)
- Redeploy an Ad Hoc version of the TouchableDisplay app directly to the iPad. (You’ll have to connect the iPad to the dev machine used in the previous steps to do this. If you search online for “Ad hoc deployment of react native app to iPad”, you'll find steps for this; it isn’t too crazy a process.)
