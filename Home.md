**Welcome to the DiaryVault wiki!**

The whole project is structured using the Domain-Driven Design pattern. You can read more about the Domain-Driven Design pattern [here](https://resocoder.com/2019/08/27/flutter-tdd-clean-architecture-course-1-explanation-project-structure/).

<img src="https://i0.wp.com/resocoder.com/wp-content/uploads/2019/08/Clean-Architecture-Flutter-Diagram.png?w=556&ssl=1" height="500px">

Currently, we have four feature folders:

1. **Auth**: Contains all the code related to user authentication, including email and password, PIN, and fingerprint login.
2. **Notes**: Contains all the code related to CRUD operations for notes.
3. **Sync**: Contains all the code related to syncing notes to cloud platforms. Currently, we support Google Drive, Dropbox, and Nextcloud.
4. **Encryption**: Contains all the code related to opt-in, per-note end-to-end encryption - key derivation, key wrapping, the encrypted notes vault, and multi-device passphrase semantics. See [[Encryption]].

You can find more information about each feature on its respective wiki page.

The project contains two build flavors:

1. [**master**](https://github.com/SankethBK/diaryvault): This is the version released on Google Play.
2. [**foss_master**](https://github.com/SankethBK/diaryvault/tree/foss_master): This is the version released on IzzyOnDroid. The difference between the master and foss_master flavors is that **master** uses Firebase for user authentication, password reset support, and provides Google Drive as a cloud backup. The main goal of **foss_master** is to remove all proprietary libraries from Google. It uses Appwrite for user authentication and password reset support, and doesn't include Google Drive as a cloud backup.


## Libraries used

1. [Flutter bloc](https://bloclibrary.dev) for state management
2. [FlutterQuill](https://pub.dev/packages/flutter_quill) for rich text editor
3. [Flutter Local Auth Invisible](https://pub.dev/packages/flutter_local_auth_invisible) for fingerprint login
4. [Dartz](https://pub.dev/packages/dartz) for functional programming
5. [SQFLite](https://pub.dev/packages/sqflite) as local database