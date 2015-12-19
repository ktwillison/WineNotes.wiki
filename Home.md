Welcome to the WineNotes wiki!
App feature overview:

Wine Notes Tab
* Enter rating info for a given wine on various dimensions
* Slider cells have specific info text that accompanies selected values
* Sliders can be slid or snapped to a clicked point, and adjust their values to be rounded to specific points for each rating dimension
* Varietal, Country and Region picker cells expand/collapse on selection
* Region picker values update to reflect country selection
* Picture can be added from camera or photo library
* Selected picture is automatically cropped to a square, and the Chrome filter is added using CoreImage
* Each dimension has an associated info text that displays some information about that dimension in a popover view
* Submitted reviews are saved in CoreData
* Tableview data is kept until submit, at which point it is reset to a blank slate

Review History Tab
* See all reviews fetched from core data, and search by title, wine varietal and aroma tag. 
* Share past reviews to Facebook
* Delete reviews from the database

Aroma Wheel
* Scent and Mouth aroma cells segue to a popover view of the aroma wheel
* Aroma wheel is rotated with a pan gesture (tap to stop)
* Wheel is drawn programmatically using UIBezierPaths, and a tap gesture recognizer calculates which aroma is tapped in order to add it to the embedded tag view
* Selected tags are added by communicating to the embedded view through NSNotificationCenter 
* Tags are arranged in a collection view layout, from which they can be removed by tapping the ‘x’ button
* Collection view is blurred using UIVisualEffectView

Share Reviews
* Allows you to connect to other users using the same app, as long as you are on the same wifi network (also works between simulator/phone for testing purposes)
* Recent reviews (in the last 6 hours) are broadcasted to connected peers both on connection and then as they are submitted (managed by a PeerConnectionManager class)
* Peers’ reviews are visible in a collection view once the connection has been accepted

Map View Tab
* Allows you to see where you have rated wines in the past
* Populates callout with wine title, varietal and image	