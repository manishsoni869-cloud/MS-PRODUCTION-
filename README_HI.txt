MS PRODUCTION V7 - शुरुआती कार्यशील build

इस build में:
- Owner password setup/login
- खाली client database (कोई निजी या demo client नहीं)
- Client CRUD, Orders CRUD और status
- Payments, expenses, monthly bill generation
- Portfolio, presentation visibility
- Client Files: 3DM/JPG/STL/Image folders; IndexedDB local file storage, upload/download/rename/delete-to-trash
- Order image upload and download
- Weight estimate calculator
- Local JSON data backup/restore
- Print to PDF via browser

महत्वपूर्ण सीमाएँ:
- यह पहला working foundation build है, पूर्ण production-certified app नहीं।
- Advanced CAD modelling और वास्तविक 3D Boolean engraving engine शामिल नहीं हैं।
- File recycle-bin restore/move/view previews, complete file backup, bill finalization/revision/audit, custom PDF templates, cloud sync, encrypted database और multi-device sync आगे के विकास चरण हैं।
- Password browser local storage में hashed है; यह server-grade security नहीं है।
- Data इसी browser/device profile में रहता है। Browser data clear न करें; नियमित backup लें।
- Cloud toggle केवल preference है; कोई cloud service connected नहीं है।

Windows EXE:
1. Windows PC पर Node.js LTS install करें.
2. इस folder में Command Prompt खोलें.
3. npm install
4. npm run dist
5. installer dist folder में बनेगा.

Android APK:
1. Android Studio और Android SDK install करें.
2. इस folder में terminal खोलें.
3. npm install
4. npm install @capacitor/core @capacitor/cli @capacitor/android
5. npx cap add android
6. npx cap sync android
7. npx cap open android
8. Android Studio में Build > Build Bundle(s) / APK(s) > Build APK(s)

Build machine की जरूरत:
Windows EXE के लिए Windows PC; APK के लिए Android Studio/SDK.
