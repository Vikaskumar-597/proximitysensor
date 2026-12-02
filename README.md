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
package com.example.exp_4o;

import android.os.Bundle;
import android.hardware.Sensor;
import android.hardware.SensorManager;
import android.widget.TextView;

import androidx.appcompat.app.AppCompatActivity;

import java.util.List;

public class MainActivity extends AppCompatActivity {

    SensorManager sensorManager;
    TextView txtSensors;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        txtSensors = findViewById(R.id.txtSensors);

        sensorManager = (SensorManager)
                getSystemService(SENSOR_SERVICE);

        List<Sensor> sensorList =
                sensorManager.getSensorList(Sensor.TYPE_ALL);

        StringBuilder result = new StringBuilder();

        result.append("Total Sensors: ")
                .append(sensorList.size())
                .append("\n\n");

        int count = 1;

        for (Sensor sensor : sensorList) {

            result.append(count++)
                    .append(". ")
                    .append(sensor.getName())
                    .append("\n");

            result.append("Vendor: ")
                    .append(sensor.getVendor())
                    .append("\n");

            result.append("Version: ")
                    .append(sensor.getVersion())
                    .append("\n");

            result.append("Maximum Range: ")
                    .append(sensor.getMaximumRange())
                    .append("\n");

            result.append("--------------------------\n");
        }

        if (sensorList.isEmpty()) {
            result.append("No sensors available.");
        }

        txtSensors.setText(result.toString());
    }
}

```
## activity_main.xml
``` xml
<?xml version="1.0" encoding="utf-8"?>
<ScrollView
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:padding="16dp">

    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:orientation="vertical">

        <TextView
            android:id="@+id/txtTitle"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:text="Available Sensors"
            android:textSize="25sp"
            android:textStyle="bold"
            android:gravity="center"
            android:padding="15dp"/>

        <TextView
            android:id="@+id/txtSensors"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:textSize="16sp"
            android:padding="10dp"/>

    </LinearLayout>

</ScrollView>

```

## OUTPUT

<img width="1248" height="738" alt="Screenshot 2026-12-02 191922" src="https://github.com/user-attachments/assets/fa0e783b-adbb-4981-b6af-4ef1b6279c7f" />
<img width="1236" height="730" alt="Screenshot 2026-12-02 191905" src="https://github.com/user-attachments/assets/177c5d5d-e1d8-47e1-b2c4-002f3cd09274" />

<img width="284" height="609" alt="Screenshot 2026-12-02 191941" src="https://github.com/user-attachments/assets/95df2675-e2a0-47ef-81a4-bd327ce3031e" />
<img width="280" height="608" alt="Screenshot 2026-12-02 192003" src="https://github.com/user-attachments/assets/3d45cce6-1f4e-4a7d-8c3d-253ca3089c01" />
<img width="274" height="606" alt="Screenshot 2026-12-02 192035" src="https://github.com/user-attachments/assets/294ed4ff-9742-45c2-88dc-7cf823a9b46f" />

## RESULT
Thus a Simple Android Application to display the details of proximity sensor using sensor manager in Android Studio is developed and executed successfully.
