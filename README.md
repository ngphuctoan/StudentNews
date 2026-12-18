# Student News

Application to auto-send student news to email

> [!WARNING]
>
> The application is currently in the process of being re-written&mdash;not in Rust :) <br>
> I will publish the final bug-fix before archiving this

## Installation

Requirements:

- Java JDK 25+ (JDK 26 recommended)
- Varlock

### Downloading JAR

You can find pre-compiled JAR in the [Releases](https://github.com/ngphuctoan/student-news/releases) section.

### Building manually

Run the Gradle task to build a fat JAR.

On Linux/macOS:

```bash
./gradlew shadowJar
```

On Windows:

```powershell
.\gradlew.bat shadowJar
```
