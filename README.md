# Ex.No:5 Develop a simple application for proximity sensor using Sensor Manager in android studio.


## AIM:

To develop a sensor application for proximity sensor using sensor manager in Android Studio.

## EQUIPMENTS REQUIRED:

Android Studio(Min.required Giraffe)

## ALGORITHM:

Step 1: Open Android Stdio and then click on File -> New -> New project.

Step 2: Then type the Application name as proximitysensor and click Next. 

Step 3: Then select the Minimum SDK as shown below and click Next.

Step 4: Then select the Empty Activity and click Next. Finally click Finish.

Step 5: Design layout in activity_main.xml.

Step 6: Display process of proximitysensor in android mobile devices.

Step 7: Save and run the application.

## PROGRAM:
```
/*
Program to print the process of proximitysensor in android mobile devices”.
Developed by:Vikaskumar M
Registeration Number : 212224220122
*/
```
## MainActivity.java:
``` java
package com.example.exp_5;
import android.os.Bundle;
import android.widget.TextView;
import android.hardware.Sensor;
import android.hardware.SensorManager;
import android.hardware.SensorEvent;
import android.hardware.SensorEventListener;

import androidx.appcompat.app.AppCompatActivity;

public class MainActivity extends AppCompatActivity
        implements SensorEventListener {

    SensorManager sensorManager;
    Sensor proximitySensor;
    TextView txtStatus;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        txtStatus = findViewById(R.id.txtStatus);

        sensorManager = (SensorManager)
                getSystemService(SENSOR_SERVICE);

        proximitySensor = sensorManager.getDefaultSensor(
                Sensor.TYPE_PROXIMITY);

        if (proximitySensor == null) {
            txtStatus.setText("Proximity Sensor Not Available");
        }
    }

    @Override
    protected void onResume() {
        super.onResume();

        if (proximitySensor != null) {
            sensorManager.registerListener(
                    this,
                    proximitySensor,
                    SensorManager.SENSOR_DELAY_NORMAL);
        }
    }

    @Override
    public void onSensorChanged(SensorEvent event) {

        if (event.values[0] <
                proximitySensor.getMaximumRange()) {

            txtStatus.setText("Object Detected");
        } else {
            txtStatus.setText("No Object Detected");
        }
    }

    @Override
    public void onAccuracyChanged(Sensor sensor, int accuracy) {
    }

    @Override
    protected void onPause() {
        super.onPause();
        sensorManager.unregisterListener(this);
    }
}

```
## activity_main.xml
``` xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:gravity="center"
    android:padding="20dp">

    <TextView
        android:id="@+id/txtTitle"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Proximity Sensor"
        android:textSize="26sp"
        android:textStyle="bold"
        android:layout_marginBottom="30dp"/>

    <TextView
        android:id="@+id/txtStatus"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Move your hand near the sensor"
        android:textSize="20sp"
        android:gravity="center"
        android:padding="15dp"/>

</LinearLayout>


```

## OUTPUT
<img width="1286" height="736" alt="Screenshot 2026-12-03 191416" src="https://github.com/user-attachments/assets/989fcc38-85a3-4691-b63f-eb19666da1d3" />
<img width="277" height="611" alt="Screenshot 2026-12-03 191425" src="https://github.com/user-attachments/assets/4369d2b5-b0a8-4a90-af37-8a38afc27f49" />
<img width="279" height="614" alt="Screenshot 2026-12-03 191434" src="https://github.com/user-attachments/assets/c9413e7e-6d44-43b7-84d0-a2650400563d" />


## RESULT
Thus a Simple Android Application to display the details of proximity sensor using sensor manager in Android Studio is developed and executed successfully.
