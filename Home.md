# Archive on Demand Project Documentation

Archive on Demand is an online video platform created by the FIT Library that makes videos of lectures and events that occur on campus available online to the FIT community and the general public. Originally built using Wordpress, this wiki documents the 2016 project to rebuild Archive on Demand on the Omeka platform. This new platform facilitates better management of digital objects and their accompanying metadata.

## INSTALLATION
WARNING: FIT IT creates daily backups so it shouldn't be necessary to reinstall. If the site crashes, FIT IT should be able to restore from a backup.

FIT IT provides us with a server running Redhat and a basic LAMP stack. Log into the server using an SSH client, such as [Putty](http://www.putty.org/), using the user name and password provided by FIT IT. The basic LAMP stack was missing a few PHP modules; though, FIT IT was informed of this, so a future installation ideally would not be missing these. If not, run the following command: 

`sudo yum install php-common php-gd php-mbstring php-mcrypt php-devel php-xml`

Omeka is installed on Redhat following the directions [here](http://omeka.org/codex/Install_on_Fedora) for installing on Fedora (Fedora is a sort of open-source version of Redhat, so most of the instructions work for both). However, we do not need to begin at the first step because they have been completed by FIT IT when creating the server. Start by creating a new MYSQL database beginning with the step "login to MYSQL as root" in step 7. Download the latest 2.* Omeka version (potential 3.* version may not be compatible with our theme) at [omeka.org](http://omeka.org) into `/var/www/html/` and configure according to instructions provided by Omeka. To download and unzip, you may need to install wget and unzip; run:

`sudo yum install wget unzip`

### CLONE AOD THEME

To add the AOD theme into the new Omeka installation, you need to clone the repository from Github. If Git is not already installed on the server, run:

`sudo yum install git`

Then, in the themes directory `/var/www/html/omeka/themes` by  issuing the command:

`sudo git clone https://github.com/fitnycdigitalinitiatives/AOD.git`

Log into Omeka Admin and activate the AOD theme under appearances.

### SYSTEM CONFIGURATION

Under navigation the link for browse, /items/browse, should be labeled "Videos"; collections browse, collections/browse, should be labeled "Channels"; create link for "Categories" at url /items/tags. Below, you will create two additional pages, About and Submissions---the Submissions should be deactivated; it doesn't need to be in the navbar because it's found on the About page.

Under settings, Results per page (public) should be '24'. This number is selected because it is divisible by the varying number of columns on the browse pages depending on the size of the screen (2, 3, 4, 6).

On the side bar, on 'Item Types' edit 'Moving Image' and add the following new elements: Identifier.YouTube, Identifier.GoogleDrive, Identifier.GoogleDriveForm (These elements are necessary to pull in content from their respective sources.)

### PLUGINS

Install the following plugins: CSV Import, Dublin Core Extended, Hide Elements, Simple Pages. All of which are available [here](http://omeka.org/add-ons/plugins/).

Via SSH connection, download and unzip plugins in the plugins folder: `/var/www/html/omeka/plugins`. Go to admin interface in Omeka and under Plugins, 'Install' plugins. 

To configure Hide Elements, hide the following under public: Format, Language, Type, Is Part Of, Identifier.YouTube, Identifier.GoogleDrive, Identifier.GoogleDriveForm

AOD currently has two Simple Pages. Here is the data for each:

Title: About

Slug: about

Parent: none

Text:

```html
<div class="main">
<h2>About</h2>
<p>Archive on Demand is a new online video platform created by the <a href="http://www.fitnyc.edu/library/">FIT Library</a>. Our goal is to make videos of lectures and events that occur on campus available online to the FIT community and the general public. This online video resource is a wonderful way to increase access to some of the lectures, events, exhibitions, and instruction happening at FIT and share them with a wider audience. We invite you to get involved. Contact the <a href="mailto:archiveondemand@fitnyc.edu">AOD</a> team for more information.</p>
<h2>Submissions</h2>
<p>Archive on Demand currently accepts videos from members of the FIT community. We would love to see what you are working on! Check out our <a href="/submissions">submissions page</a> for more information. To arrange the recording of an upcoming campus event, contact the <a href="http://it.fitnyc.edu/services/tdt/audiovisual/">Technology Development Team</a>.</p>
<h2>Channels</h2>
<p>Archive on Demand’s channels feature videos from a wide-range of FIT Schools and Departments where you will find faculty lectures, guest speakers, museum exhibitions, special events, and student fashion shows.</p>
<div class="collections">
[collections num='20']
</div>
</div>
<div id="sidebar">
<div class="related_items">
<h2>Recent Videos</h2>
[recent_items num='5']
</div>
</div>
```

Title: Submissions

Slug: submissions

Parent: About

Text:

```html
<div class="form-box">
<div class="form-container">
<iframe src="https://docs.google.com/forms/d/1Ntiyk3Di8eXMVPdiZdT8jZ3yMZB1uR1WKJIKvG1Vags/viewform?embedded=true" width="760" height="500" frameborder="0" marginheight="0" marginwidth="0">Loading...</iframe>
</div>
</div>
```

### IMPORTING DATA/VIDEOS

WARNING: if you are working from a backup, this can be skipped because all of this data will already be here.

The master metadata spreadsheet can be found [here](https://docs.google.com/a/fitnyc.edu/spreadsheets/d/1iNm3LcQf5OdtP9228qKLXh3qdZw02Et79lQYkoochYw/edit?usp=sharing).

Using Google Docs, download this file as a CSV file, and then import it using the CSV Import plugin. Directions for using this plugin are found [here](http://omeka.org/codex/Plugins/CSV_Import_2.0).

The Item Type must be "Moving Image" and the Collections ('Channels') will need to be entered manually (unless you want to go through the trouble of using the modified version of the plugin available [here](https://github.com/Daniel-KM/CsvImport) which can be a little complicated). Make all items Public. Last it is important to enter the pipe symbol `|` as the "Element Delimiter". On the next page, match the spreadsheet column heading with the corresponding Dublin Core element. There are a few exceptions to this. "Channel" will not have an element, that will need to be manually entered as the Collection. The "Category" is the item tag; do not select an element to map here, but select "Tags" in the checkbox. Last, "Series" maps to the element "Is Part Of".

## MANAGING THE SITE

For a general overview of using Omeka, please visit the official [documentation](http://omeka.org/codex/Documentation). 

The important distinction between a generic Omeka installation and the installation customized for Archive on Demand is that normally Omeka imports both metadata and digital objects into its system. With Archive on Demand, however, only the metadata is imported and the digital objects reside in YouTube and Google Drive, where they can linked to or embeded.

### IMPORTING NEW DATA/VIDEOS

New data/videos can be added as explained [above](https://github.com/fitnycdigitalinitiatives/AOD/wiki/AOD-PROJECT-DOCUMENTATION#importing-datavideos) by uploading CSV files with new data in the manner of the [master spreadsheet](https://docs.google.com/a/fitnyc.edu/spreadsheets/d/1iNm3LcQf5OdtP9228qKLXh3qdZw02Et79lQYkoochYw/edit?usp=sharing). See instructions [here](https://drive.google.com/open?id=1aWr35Xni-VU1PKG9BmUxPijhqcs3ZqVIaI9jzQAUtmg) for transcribing metadata.

New data/videos can also be added manually in the Omeka Admin. Under Items, select 'Add an Item' and then fill out the applicable metadata fields. It is important to note the fields for Identifier.YouTube, Identifier.GoogleDrive, Identifier.GoogleDriveForm are under the tab 'Item Type Metadata'. It is crucial to include the YouTube Identifier if the video is going to display on the item's page. In the sidebar, the item can be designated as 'Public' and/or 'Featured' (which will include it on AOD's homepage. Also, indicated here what collection the item is part of. Last, the tab 'Tags' is where the 'Categories' are entered.