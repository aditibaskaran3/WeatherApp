<h1 align="center">Weather App GUI</h1>

<p align="center">
A Java Swing application that provides real-time weather information using the Open-Meteo API.
</p>

<!-- <p align="center">
    <img src="Screenshot_15.png" width="700">
</p> -->

<hr>

<h2>Introduction</h2>

<p>
Weather App GUI is a desktop application developed using Java Swing that allows users to search for any city and view its current weather conditions in real time. The application integrates with the Open-Meteo Geocoding API and Open-Meteo Weather API to retrieve live weather information and display it through a graphical user interface.
</p>

<p>
The application displays:
</p>

<ul>
<li>Current Temperature</li>
<li>Weather Condition</li>
<li>Humidity</li>
<li>Wind Speed</li>
</ul>

<hr>

<h2>Features</h2>

<ul>
<li>Real-time weather information</li>
<li>Search weather by city name</li>
<li>User-friendly Java Swing interface</li>
<li>Weather icons based on current weather conditions</li>
<li>Displays temperature, humidity, and wind speed</li>
<li>Uses Open-Meteo APIs without requiring an API key</li>
</ul>

<hr>

<h2>Technologies Used</h2>

<ul>
<li>Java 21 (Compatible with Java 18 or later)</li>
<li>Java Swing</li>
<li>HTTPURLConnection</li>
<li>JSON Simple Library (json-simple-1.1.1)</li>
<li>Open-Meteo Geocoding API</li>
<li>Open-Meteo Weather API</li>
<li>Eclipse IDE / IntelliJ IDEA</li>
</ul>

<hr>

<h2>Project Structure</h2>

<pre>
WeatherAppGUI-Java-main
│
├── src
│   ├── AppLauncher.java
│   ├── WeatherApp.java
│   ├── WeatherAppGui.java
│   └── assets
│
├── lib
│   └── json-simple-1.1.1.jar
│
├── Screenshot_15.png
└── README.md
</pre>

<hr>

<h2>Class Description</h2>

<h3>AppLauncher.java</h3>

<p>
The entry point of the application. It launches the Weather App GUI using the Java Swing Event Dispatch Thread.
</p>

<h3>WeatherAppGui.java</h3>

<p>
Responsible for designing the graphical user interface. It manages user interactions, accepts city names, displays weather information, and updates weather icons based on the retrieved data.
</p>

<h3>WeatherApp.java</h3>

<p>
Contains the application's backend logic. It communicates with the Open-Meteo APIs, retrieves geographical coordinates, fetches weather data, parses JSON responses, converts weather codes into readable weather conditions, and returns the processed data to the GUI.
</p>

<hr>

<h2>APIs Used</h2>

<ul>
<li><strong>Open-Meteo Geocoding API</strong> – Converts city names into latitude and longitude coordinates.</li>
<li><strong>Open-Meteo Weather API</strong> – Retrieves current weather information using latitude and longitude.</li>
</ul>

<hr>

<h2>Prerequisites</h2>

<ul>
<li>Java JDK 18 or later (Recommended: JDK 21)</li>
<li>Eclipse IDE or IntelliJ IDEA</li>
<li>Internet connection</li>
<li>json-simple-1.1.1.jar library</li>
</ul>

<hr>

<h2>Installation</h2>

<ol>
<li>Clone the repository.</li>
<li>Open the project in Eclipse or IntelliJ IDEA.</li>
<li>Add <code>json-simple-1.1.1.jar</code> to the project's build path if it is not automatically detected.</li>
<li>Run <strong>AppLauncher.java</strong>.</li>
<li>Enter a city name and click the Search button to view the weather details.</li>
</ol>

<hr>

<h2>Application Workflow</h2>

<ol>
<li>The user enters a city name.</li>
<li>The Geocoding API retrieves the latitude and longitude of the city.</li>
<li>The Weather API fetches the current weather information.</li>
<li>The JSON response is parsed.</li>
<li>The application displays the weather information in the GUI.</li>
</ol>

<hr>

<h2>Future Enhancements</h2>

<ul>
<li>7-day weather forecast</li>
<li>Hourly weather forecast</li>
<li>Air Quality Index (AQI)</li>
<li>Sunrise and sunset information</li>
<li>Dark mode</li>
<li>Favorite cities</li>
<li>Automatic location detection</li>
<li>Weather alerts</li>
</ul>


<h2>License</h2>

<p>
This project is developed for educational and learning purposes.
</p>
