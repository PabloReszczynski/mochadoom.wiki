# Cloning the Git Project

The following steps work on Eclipse Mars 2:

1. Copy this link: https://github.com/PaperTanuki/mochadoom.git
2. In Eclipse, from the File menu -> Import... and select Git -> Project from Git
3. Select Clone URI
4. Paste the link in the URI field
5. Enter your Username and Password for Git
6. When choosing how to import, choose "Import as a General Project"
6. Now you should see a MochaDoom folder in the Package Explorer and the Navigator

# Compiling the Project

1. In the Navigator, expand the project folder
2. Right-click on the "pom.xml" file
3. Select "Run As" and choose "Maven build"
4. Write "verify" on the "Goals" field and click "Run"
5. Wait until the compiler finishes
6. Now you should see a "mochadoom-1.6.1-SNAPSHOT.jar" file at (folder where you have the workspace/git/mochadoom/target/)

# Running the Project

1. Copy the "mochadoom-1.6.1-SNAPSHOT.jar" file into (directory/src/main/config/)
2. Now you just have to double-click that file and DOOM!...I mean, BOOM!!