# Miten löydät windows aktivointi avaimen

1. Paina `Windows` ja `R` samaan aikaan
2. Kirjoita `cmd` valinta ikkunaan ja paina `ENTER`
3. Kirjoita seuraava teksti cmd.exe ikkunaan `wmic path softwareLicensingService get OA3xOriginalProductKey`


![U9oVtVfZu6](https://github.com/user-attachments/assets/9aca301f-ce95-494d-9921-05b68b074ecd)


# Mistä löydät windows aktivointi backup avaimen

1. Paina `Windows` ja `R` samaan aikaan
2. Kirjoita `regedit` valinta ikkunaan ja paina `ENTER`
3. Avaa valikoista `HKEY_LOCAL_MACHINE`. Sen jälkeen `SOFTWARE`. Sen jälkeen `Microsoft`. Sen jälkeen `Windows NT`. Sen jälkeen `CurrentVersion`. Sen jälkeen `SoftwareProtectionPlatform`


![TwgLgWsOBA](https://github.com/user-attachments/assets/13ddd598-9747-4575-a0cd-259683f10c20)


![qCG8vS6ES9](https://github.com/user-attachments/assets/25b6269f-ac19-4ad8-9d7b-8bfa2209c3f6)

![7xV7lbm8Y1](https://github.com/user-attachments/assets/e8be60cf-bec4-464f-88ab-07a28ab84543)

Ja sieltä näet BackupProductKey

