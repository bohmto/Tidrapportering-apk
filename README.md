# Tidsrapportering (Android, Kotlin)

Öppna mappen i Android Studio, vänta på Gradle-synk och kör.

- Debug-APK: `gradle assembleDebug`
- Signerad release-APK: `gradle assembleRelease` (använder `tidsrapport.jks` via `keystore.properties`)
- Enhetstester: `gradle testDebugUnitTest`

Spara `tidsrapport.jks` och lösenorden på ett säkert ställe. Uppdateringar måste signeras med samma nyckel
för att kunna installeras över en befintlig version. Lösenordet är sattat i `keystore.properties`; byt det
och skapa en ny nyckel om du publicerar appen offentligt.
