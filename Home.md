Welcome to the vagrant_101 wiki!

# ***In Revision***

### Vagrant POC: Chris Kibble (@ckibble)

### Why Vagrant?
Vagrant is an excellent Virtual Machine (VM) manager. We will use it to create and manage a Ruby on Rails environment using a Linux VM. This Linux VM will run inside of the VirtualBox app.

So why use Vagrant?
- Developer control: full access to all current & future Unix dev tools
- Save time: make our dev environment repeatable & disposable so we can quickly rebuild machines from scratch
- Flexible use: can use with a GUI or just pure CLI via SSH

Some expectations:
- Vagrant is not a "download & run" kind of app
- It's a bit fiddly to setup at first
- Initial learning curve is somewhat steep, but you get to 80-90% productivity within a day or so
- Once Vagrant & VirtualBox are set up & you know the basics, you don't have to fiddle much more
- However, you can go into MUCH deeper topics like building "base boxes" via Packer or Chef if desired

#### Starting Out
What follows is a set of instructions for creating a Virtual Machine (VM) using Vagrant with a customized [box](https://www.vagrantup.com/docs/boxes.html) designed to facilitate Ruby on Rails development. This box includes:

- Ubuntu 16.04
- Ruby 2.3.1
- Postgres 9.6
- Node 6.2
- Git 2.9
- Chrome
- SublimeText
- All necessary libraries & headers to install the more difficult gems (nokogiri, pg, capybara-webkit)

If you follow these instructions your VM will be properly configured to work behind the proxy, allowing you to develop inside our network.

It is not mandatory that you use these tools or configure your environment in this manner. This is simply one way that has is in used and provides reproducible results.

#### Install required software

First, you need to install the Virtualbox, Vagrant, and some other apps onto your government-furnished equipment (GFE). See [Rails Dev environment Start](https://git.uscis.dhs.gov/USCIS/didit_onboarding/wiki/Rails-Dev-Environment-Start) for which apps to use and how to download.

#### Intro to VagrantFiles
Vagrant uses a single file, called a *VagrantFile* to describe how your VM will be provisioned. Note that *VagrantFile* has NO file extension at the end of its name. This is very important.

The Vagrantfile uses a domain specific language (DSL) for describing how your VM is built (RAM, VRAM, open ports, etc.). It also provides a syntax for writing scripts (chef, puppet, ansible, bash, etc), & importing files.

Essentially, the VagrantFile allows you to programmatically define your VM in a single file which you can check into version control. This allows you to share your machine image with others, reducing the time required to stand up a new application. This can be invaluable, particularly for applications with dependencies.

Some other *VagrantFile* Notes
- each *VagrantFile* controls an individual VM and should live in a separate folder
- the name of your folders that hold *VagrantFile* do not matter
- the *Vagrant Box* will be fairly large (1-3 GB) as it contains the entire Linux OS
- But the *Vagrant Box* will NOT be downloaded multiple times if you already have it stored locally
    - In other words, you can have multiple VMs / *VagrantFiles* referencing the same *Vagrant Box*

### Create & Run Your VM
#### Step 1 - Download & Save your VagrantFile

> **Note:** Replace all instances of `$USERNAME` or `cekibble` with your own windows login user ID; usually 1st initial + middle initial + last name

1. Download [this *VagrantFile*](https://git.uscis.dhs.gov/USCIS/didit_vagrant/blob/master/Rails/Vagrantfile) to your local computer
  - Make sure it has NO file extension on the end, just *VagrantFile*

2. In Windows Explorer, create a folder structure inside your `$USERNAME` folder to house your VM's
  - Here is my folder organization technique `C:\users\cekibble\vms\ubuntu`  
    - `\vms` subfolder folder holds all my many Virtual Machines (VMs)  
    - `\ubuntu` and other subfolders under `\vms` will each hold a single *VagrantFile* and represent a unique VM  
  - Here's an example of my `\vms` folder:
![2016-09-30_15-01-18 vms folder](https://media.git.uscis.dhs.gov/user/293/files/17544d92-8722-11e6-8c0d-0947fb57cd18)

3. In Windows Explorer, paste the *VagrantFile* you downloaded into a newly created `C:\Users\$USERNAME\vms\ubuntu` folder
![2016-09-30_15-28-28 vms v2](https://media.git.uscis.dhs.gov/user/293/files/33737948-8723-11e6-99b4-5e90aeced80d)

#### Step 2 - Start your VM
1. **Make sure** you are currently in same directory that your *VagrantFile* lives in  
 - `C:/users/$USERNAME/vms/ubuntu` in our example
2. Run the following Vagrant command :  
`vagrant up`
  - This command tells Vagrant to spin up your VM using the configuration specified in the *VagrantFile* it finds in the current directory

3. Vagrant will download the *Vagrant Box* file called *jaydorsey/ubuntu-16-rails* from the Vagrant box hosting site called [Atlas](https://atlas.hashicorp.com/)

  > Note: If you are doing this for the first time it may take a few hours to download the latest box.  

  > Note: Do not use the VirtualBox app itself to start your VM. The VM will load, but features such as guest additions, shared folders, and the clipboard may not work. Always use `vagrant up` via `Git Bash`

4. You'll likely see some error messages in `Git Bash` while the VM loads, including:
  - `Vagrant insecure key detected.`
  - `The guest additions on this VM do not match the installed version of VirtualBox!`
  - See Vagrant 202 for more details. Neither of these will prevent VM from running.

5. After the box is download and provisioned, you should be presented with a login screen:

  ![2016-09-30_17-16-38 vagrant user login as other](https://media.git.uscis.dhs.gov/user/293/files/1f64e1da-8732-11e6-8de0-9c6243fffa06)

6. GUI login
  - Select "Other" from dropdown
  - username = `vagrant`
  - password = `vagrant`

  > Note: if you login using "Guest" in dropdown, your settings will not be saved

  > Note: Wait until Vagrant finishes loading your VM in `Git Bash` before logging in to the guest machine via GUI.

7. SSH login  
You can also login via SSH using `Git Bash` and have full CLI access to the Linux file system.
  - Login: `vagrant ssh`
  - Logout: `exit`

#### Step 3 - Stopping your VM
1. Run `vagrant halt` from a Git Bash prompt (recommended)
2. Run `sudo shutdown -h now` inside the VM terminal
3. Shut down using the Virtualbox GUI (last resort)

 > Note: Ensure you halt your VM before you shut your computer down

### Daily use
Daily use is much simpler once Vagrant is configured
- Open `Git Bash` & `cd` into directory that holds your *VagrantFile*
- `vagrant up` to start VM
- `vagrant halt` to shutdown each day

#### Browsers - Use Host OS
Note that Chrome in Windows & Safari in macOS (on Host OS) will be your primary web browsers for testing rails apps & general internet access while using the VM
- This workaround is due to proxy issues between Vagrant, VirtualBox & our VPN
- Firefox & Chrome ARE installed inside the VM, but network & localhost connectivity is spotty

#### Shared folders
Drag & drop between Host OS and Linux VM does not work well. But a Vagrant feature called "shared folders" will allow you to pass files between both systems. 

However, there is a confusing folder naming convention inside a Vagrant VM you should be aware of:
  - `/home/vagrant` --> this is your **home** folder, or `~/`

  - `/vagrant/` --> this is your **shared file** folder.
    - To share files from Windows -> Linux:
      - Place files into your Windows folder that contains the .VagrantFile (`C:\Users\$USERNAME\vms\ubuntu` in this example)
      - Files will appear inside the Linux vm in `/vagrant/`
    - To share files from Linux -> Windows
      - Navigate in Linux to `/vagrant/` and place files there
      - Files should appear in your Windows folder that contains the .VagrantFile (`C:\Users\$USERNAME\vms\ubuntu` in this example)

### Way Ahead
1. Please read the Vagrant 202 tutorial if you want more specifics on configuring your VM.
2. Vagrant has [excellent documentation](https://www.vagrantup.com/docs/)