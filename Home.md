Welcome to the 3D_brain_atlas_registration wiki!
here's a detailed set of instructions on how to use QUICKNII for 3D brain atlas registration:

---

**Step-by-Step Guide to Using QUICKNII for 3D Brain Atlas Registration**

1. **Preparation of Image Files:**
    - Ensure you have downloaded all the necessary images.
    - Rename each image sequentially in the following format:
        - `NMDA2a_s001.jpg`
        - `NMDA2a_s002.jpg`
        - ...
    This will help in maintaining the order of the slices.

2. **Generating the XML File:**
    - Navigate to the QuickNII folder and locate the **filebuilder** tool.
    - Launch the filebuilder.
    - Within the filebuilder interface, select all the renamed image files.
    - After selecting the images, click on the option to **save XML file**.
    - It's crucial to save this XML file in the same directory where all your image files are located. This ensures that QuickNII can easily reference and access the images during the registration process.

3. **Using QuickNII for Registration:**
    - Open the QuickNII software.
    - Once inside, click on the **manage data** option.
    - Now, click on **load XML**.
    - Navigate to the directory where you saved your XML file and select it.
    - The software will now use the XML file to reference and load all the image slices for registration.

---

