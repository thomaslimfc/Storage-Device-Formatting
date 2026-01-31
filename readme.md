# Hard Drive Format using DiskPart

### Step 1: Run Command Prompt as Administrator

1. Press Windows + X on your keyboard.
2. Select Terminal (Admin) from the menu.
3. If prompted by User Account Control (UAC), click Yes to allow the program to make changes to your computer.


### Step 2: Run DiskPart

1. In the Command Prompt window, type diskpart and press Enter.
   ```
    diskpart
   ```
1. Wait for DiskPart to open.
   - You will see a new prompt that says DISKPART>.


### Step 3: List All Disks

1. Type list disk and press Enter.
   ```
    list disk
   ```
2. DiskPart will display a list of all disks connected to your computer.
   - Each disk will be listed with a number (e.g., Disk 0, Disk 1, Disk 2).


### Step 4: Select the Disk to Clean

1. Identify the disk you want to clean by its number.
   - For example, if the disk you want to clean is Disk 1, type select disk 1 and press Enter.
    ```
    select disk 2
    ```
2. DiskPart will confirm that Disk 2 is now the selected disk.


### Step 5: Verify the Selected Disk
1. Type detail disk and press Enter.
    ```
    detail disk
    ```
2. DiskPart will display detailed information about the selected disk.
   - Verify that you have selected the correct disk by checking its size and other details.


### Step 6: Clean the Disk
1. Type clean and press Enter.
    ```
    clean
    ```
2. DiskPart will remove all partitions and data from the selected disk.
   - You will see a message confirming that the disk has been cleaned.


### Step 7: Create a New Partition
1. Type create partition primary and press Enter.
    ```
    create partition primary
    ```
2. DiskPart will create a new primary partition on the disk.
   - You will see a message confirming that the partition has been created.


### Step 8: Select the New Partition
1. Type select partition 1 and press Enter.
DiskPart will confirm that Partition 1 is now the selected partition.
    ```
    select partition 1
    ```


### Step 9: Format the Partition
1. Type format fs=ntfs quick and press Enter.
   - This command will format the partition with the NTFS file system using a quick format.
   - If you prefer to use the FAT32 file system, replace ntfs with fat32.
    ```
    format fs=ntfs quick
    ```
2.DiskPart will format the partition. You will see a message confirming that the format is complete.


### Step 10: Assign a Drive Letter
1. Type assign letter=X and press Enter.
   - Replace X with the drive letter you want to assign to the partition (e.g., assign letter=D).
   - DiskPart will assign the specified drive letter to the partition. You will see a message confirming that the drive letter has been assigned.
    ```
    assign letter=X
    ```
1. DiskPart will assign the specified drive letter to the partition.
   - You will see a message confirming that the drive letter has been assigned.


### Step 11: Exit DiskPart
1. Type exit and press Enter.
    ``` cmd
    exit
    ```
2. DiskPart will close, and you will return to the regular Command Prompt.


### Step 12: Close Command Prompt
1. Type exit and press Enter again to close the Command Prompt window.
    ``` cmd
    exit

Your hard drive is now cleaned, formatted, and ready for use. 
- This method should work in most scenarios, but if you encounter any errors, make sure to check the disk's health and connections.







