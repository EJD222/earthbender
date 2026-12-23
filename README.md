<a id="readme-top"></a>

<div align="center">
  <h1>Earthbender 🌍🌱♻️</h1>
  <p>A mobile app that makes sustainable living habits easier to track and more rewarding</p>
  <p><a href="Earthbender.apk">Download the APK</a></p>
</div>

<details>
  <summary>Table of Contents</summary>
  <ol>
    <li>
      <a href="#about-the-project">About The Project</a>
      <ul>
        <li><a href="#built-with">Built With</a></li>
      </ul>
    </li>
    <li>
      <a href="#getting-started">Getting Started</a>
      <ul>
        <li><a href="#prerequisites">Prerequisites</a></li>
        <li><a href="#installation">Installation</a></li>
      </ul>
    </li>
    <li><a href="#usage">Usage</a></li>
    <li><a href="#project-structure">Project Structure</a></li>
    <li><a href="#contributors">Contributors</a></li>
  </ol>
</details>

## About The Project

Earthbender is a mobile application designed to raise awareness of and engagement in sustainable living habits. Users add sustainable actions to a to-do list and earn badges as rewards for completing them.

It was our final project for the PDC03 course (BSIT, Year 3) at Angeles University Foundation.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Built With

![C#](https://img.shields.io/badge/C%23-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![Xamarin.Forms](https://img.shields.io/badge/Xamarin.Forms-3498DB?style=for-the-badge&logo=xamarin&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)

| Area | Tools |
|---|---|
| Language | C#, XAML |
| Framework | Xamarin.Forms 5.0, .NET Standard 2.1 |
| Platform | Android |
| Pattern | MVVM with CommunityToolkit.Mvvm |
| Data | SQLite with Entity Framework Core 5 |
| Libraries | Xamarin.Essentials, Xamarin Community Toolkit |
| Tools | Visual Studio, NuGet, Git |

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Getting Started

### Prerequisites

- Visual Studio with the Xamarin workload
- An Android emulator or device

Microsoft ended support for Xamarin in May 2024, so newer Visual Studio versions may not build this project.

### Installation

1. Clone the repo
   ```sh
   git clone https://github.com/EJD222/Earthbender.git
   ```
2. Open `Earthbender.sln` in Visual Studio
3. Restore the NuGet packages
4. Set `Earthbender.Android` as the startup project and run it

To try the app without building it, install [`Earthbender.apk`](Earthbender.apk) on an Android device.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Usage

- **Actions:** add, view, update and delete sustainable actions, each with a category (Fire, Water, Air or Earth), impact level and frequency.
- **Home:** see your daily, monthly and quarterly actions.
- **Profile:** check your points and badges, or reset them.

| Badge | How to earn it |
|---|---|
| Fire, Water, Air and Earth Bender | 5 points in that category |
| Avatar | 20 points in total |

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Project Structure

```
Earthbender/
├── Earthbender.sln
├── Earthbender.apk
└── Earthbender/
    ├── Earthbender/            shared app: Models, Views, ViewModels, Services
    └── Earthbender.Android/    Android project
```

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Contributors

- Elmalia Jane S. Diaz ([@EJD222](https://github.com/EJD222))
- Joshua Benneth P. Daguio ([@JoshDaguio](https://github.com/JoshDaguio))

## Copyright and Disclaimer

Copyright © Elmalia Jane S. Diaz and Joshua Benneth P. Daguio. All rights reserved. Please do not copy, reuse or redistribute this code without permission. This notice covers the original source code only, not third-party characters, names, artwork or other assets.

This is an unofficial student project inspired by Avatar: The Last Airbender, which belongs to Paramount and Nickelodeon. It is not affiliated with or endorsed by them. Icons and images belong to their respective creators.

<p align="right">(<a href="#readme-top">back to top</a>)</p>
