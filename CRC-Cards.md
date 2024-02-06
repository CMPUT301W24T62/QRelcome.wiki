

c:QRGen
r: Scanning: convert the QR code to string, check user into event and update the database, store user location.
   Creating: converts events into QRcode.
c: camera, geo location, photos, AtendeeUser, OrganizingUser.

c: User
R: store and retreive user info, give access to location.
c: Admin, attendee, organizer, location

C:location
R: strore lat and long of a particular location, declined by user if they do not want to keep geolocation active, show up on map, hold location of users arcade scans.
C: QRcode, Users, Map, Account, Photo.