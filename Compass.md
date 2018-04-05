# Compass

A compass shows the current orientation of a map or scene by displaying a compass icon that points towards North. The icon can be tapped to reset the map/scene to 0 degrees orientation. By default the icon is hidden any time the map/scene is orientated to 0 degrees. The auto hide behavior can be disabled using `Compass.setAutoHide(false)`.

## Workflow 1

The simplest workflow is to instantiate a `Compass` and call `Compass.addToGeoView(GeoView)` to display it within the GeoView. Optionally, setter methods may be called to override some of the default settings. This workflow gives the app no control over the position of the compass - it's always placed at the top-right corner of the GeoView.

For example in Java:
```java
mCompass = new Compass(mGeoView.getContext());
mCompass.setAutoHide(false); // optionally override default settings
mCompass.addToGeoView(mGeoView);
```

and the same thing in Kotlin:
```kotlin
val compass = Compass(this)
with (compass) {
    isAutoHide = false
    addToGeoView(geoView)
}
```

## Workflow 2

Alternatively, the app could define a `Compass` anywhere it likes in its view hierarchy, because `Compass` extends the Android `View` class. The app then calls `Compass.bindTo(GeoView)` to make it come to life as a compass for the given GeoView. This workflow gives the app complete control over where the compass is displayed - it could be positioned on top of any part of the GeoView, or placed somewhere outside the bounds of the GeoView.

Here's example XML code that puts a compass on top of the top-left corner of the GeoView and overrides the default
values of `autoHide`, `height` and `width`:

```xml
<?xml version="1.0" encoding="utf-8"?>
<android.support.constraint.ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    tools:context="com.esri.arcgisruntime.demo.weatherapp.MainActivity">

    <!-- In this example the GeoView is a MapView -->
    <com.esri.arcgisruntime.mapping.view.MapView
        android:id="@+id/geoView"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintLeft_toLeftOf="parent"
        app:layout_constraintRight_toRightOf="parent"
        app:layout_constraintTop_toTopOf="parent">
    </com.esri.arcgisruntime.mapping.view.MapView>

    <com.esri.arcgisruntime.toolkit.compass.Compass
            android:id="@+id/compass"
            compass.autoHide="false"
            compass.height="60"
            compass.width="60"
            android:layout_width="60dp"
            android:layout_height="60dp"
            android:layout_margin="10dp"
            app:layout_constraintTop_toTopOf="parent"
            app:layout_constraintLeft_toLeftOf="parent" />

</android.support.constraint.ConstraintLayout>
```

Here's example Java code to bind the `Compass` to the GeoView:

```java
mCompass = (Compass) findViewById(R.id.compass);
mCompass.bindTo(mGeoView);
```

and the same thing in Kotlin:
```kotlin
compass.bindTo(geoView)
```