https://borncity.com/blog/2026/11/27/fix-fuer-leeren-white-screen-office-dialog-bug-in-microsoft-365-apps/

Fix für "leeren" (white screen) Office-Dialog-Bug in Microsoft 365-Apps

Das Problem wurde in Version 2611 (Build 16.0.20625.20142) behoben. Es kann laut Microsoft aber vorkommen, dass die zu aktualisierenden Anwendungen sich nicht starten lassen. Dann soll man alle Dokumente speichern (bei nicht reagierenden Apps schwierig), die Eingabeaufforderung mit Administratorenrechten öffnen, und folgenden Befehl ausführen:
 Workaround:

    Close all Office applications.

    Open PowerShell as Administrator.

    Run the following command:

& "$env:ProgramFiles\Common Files\Microsoft Shared\ClickToRun\OfficeC2RClient.exe" /update user updatetoversion=16.0.20527.20196

    Wait for the downgrade to complete.

    Open Word and try signing in again.

    Temporarily disable automatic Office updates under File → Account → Update Options → Disable Updates.

    Re-enable automatic updates once a fixed build becomes available. 



Hier für Office 20XX hat eine manuelle Aktivierung via cscript und Lizenzschlüssel geholfen:
<code>cscript C:\Program Files\Microsoft Office\root\Office16\OSPP.VBS" /inpkey:XXXXX-XXXXX-XXXXX-XXXXX-XXXXX</code>
