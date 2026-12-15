# YFNA: Your Friendly Neighbourhood Application

A Flutter prototype for reporting campus and civic issues with a photo, then sorting each report to the right department.

## How it works

1. **Log in** and pick a mode.
2. **Report a complaint:** choose a photo of the problem (broken light, leak, garbage and so on) and submit it. The reporter sees the status of their last complaint.
3. **Supra.ai review:** the review screen lists every complaint. Each one is tagged with a problem type (Electrical, Water, Infrastructure, Cleanliness) and routed to a department, which updates the status the reporter sees.

## Current state

This is an early hackathon prototype. Classification is picked by hand on the review screen, standing in for the planned image model, and complaints are kept in memory for the demo. Firebase is initialised but not yet used for storage.

## Next steps

- Classify the photo automatically with an image model
- Save complaints in Cloud Firestore so they sync across devices in real time
- Add location to each report and a status timeline

## Tech

Flutter (Dart), `image_picker`, Firebase Core and Cloud Firestore.

## Run it

```bash
flutter pub get
flutter run -d chrome   # or an Android device
```
