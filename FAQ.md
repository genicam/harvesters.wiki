# I actually loaded a ``.cti`` file but Harvester returns me an error

Following the "Getting started" page, I actually pointed out the location where my target CTI files are located. However, Harvester raises the following exception.

```
_gentl.LoadLibraryException: GenTL exception: Failed to load CTI file; /home/server/Desktop/ctifiles/GxGVTL.cti: invalid ELF header (ID: -10001)
```

## Answer

Are you sure the CTI file is for yoru target operating system? In general, CTI files are system dependent and usually doesn't work on other operating systems; so the Windows version works only on Windows and the others as well. Please make sure if the CTI file is generated for your target operatingsystem.

# Images in ``.rst`` files are not displayed on my web browser

Any image in .rst files is not correctly displayed on my web browser while I'm trying it at my office. However, they are actually displayed if I browse them on my private laptop. What is the difference?

## Answer

Perhaps your company's Proxy server could be blocking you to access the resources in GitHub domain. In this case, you should browse the ``.rst`` file locally.

First, you should clone out repository:

Then install a restructured text file browser called ``restview``:

    $ pip install restview

Finally, open the README.rst in your working copy from it:

    $ restview README.rst

``restview`` will open your default web browser and show the contents of the ``.rst`` file. In the displayed contents the images in the ``.rst`` file should be correctly displayed.