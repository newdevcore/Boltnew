# Importul arhivei RideGo

Arhiva de reconstrucție trebuie încărcată ca fișier binar în rădăcina repository-ului, cu numele exact:

`RideGo-Reconstructed-Workspace.zip`

Pași:
1. Deschide https://github.com/newdevcore/Boltnew
2. Alege **Add file → Upload files**.
3. Selectează fișierul `RideGo-Reconstructed-Workspace.zip` pe care l-ai atașat în conversație.
4. Apasă **Commit changes** pe branch-ul `main`.

Workflow-ul `.github/workflows/android.yml` este pregătit să extragă arhiva în workspace și să execute `gradle :app:assembleDebug`. După commit, verifică tab-ul **Actions**. Dacă build-ul eșuează, logul va indica prima eroare de compilare care trebuie reparată.

Notă: această arhivă provine din decompilare. Chiar dacă proiectul compilează, comportamentul aplicației nu este garantat până la restaurarea celor 63 de metode eșuate și a dependențelor lipsă.
