This page describes how to get Species Explorer configured to carry our ecological niche models under windows.

## Install the Species Explorer plugin

This is the normal workflow for installing any QGIS plugin:

Plugins -> Manage and Install Plugins ... -> "All" tab -> Seach for "Species"

![2018-12-09 06_34_57-plugins _ all 247](https://user-images.githubusercontent.com/178003/49693484-ef0e2c00-fb7c-11e8-9955-8108b879b4bd.png)

Now click "Species Explorer" then click the "Install plugin" at bottom right of the dialog.

Wait a few moments while it downloads and installs the plugin.

## Install openModeller

Open your browser at http://openmodeller.sf.net


![2018-12-09 06_28_43-openmodeller - official website](https://user-images.githubusercontent.com/178003/49693486-ef0e2c00-fb7c-11e8-861f-8db903d5d964.png)

Click on the windows download link (or just click [here](http://sourceforge.net/projects/openmodeller/files/openModeller/1.5.0/openModellerSetup1.5.0.exe/download)) and you will be presented with this ad-strewn rather spammy looking page:


![2018-12-09 06_29_08-download openmodeller from sourceforge net](https://user-images.githubusercontent.com/178003/49693485-ef0e2c00-fb7c-11e8-8a1c-1427a6e488fa.png)


That's all part of the long sad story of how sourceforge (which was once the GitHub of the developer world) sold its soul to advertisers. Well so be it, openModeller lives on at sourceforge, so that is where you need to download it from.

Now run through the openModellerSetup executable, giving it the needed permissions along the way...

![2018-12-09 06_45_25-openmodeller 1 5 0 setup](https://user-images.githubusercontent.com/178003/49693541-6c866c00-fb7e-11e8-875d-7a8d78ba42a4.png)

![2018-12-09 06_45_33-openmodeller 1 5 0 setup](https://user-images.githubusercontent.com/178003/49693540-6bedd580-fb7e-11e8-9047-589414c7a787.png)



![2018-12-09 06_47_03-openmodeller 1 5 0 setup](https://user-images.githubusercontent.com/178003/49693538-6bedd580-fb7e-11e8-8ee1-e485de30e981.png)

![2018-12-09 06_47_47-openmodeller 1 5 0 setup](https://user-images.githubusercontent.com/178003/49693544-6d1f0280-fb7e-11e8-9a54-56ebe0873e8e.png)


![2018-12-09 06_45_50-openmodeller 1 5 0 setup](https://user-images.githubusercontent.com/178003/49693539-6bedd580-fb7e-11e8-976d-6ecba406fdae.png)



![2018-12-09 06_48_00-openmodeller 1 5 0 setup](https://user-images.githubusercontent.com/178003/49693542-6c866c00-fb7e-11e8-9109-b637a2913ff6.png)

![2018-12-09 06_47_51-openmodeller 1 5 0 setup](https://user-images.githubusercontent.com/178003/49693543-6d1f0280-fb7e-11e8-85d5-5ffa21054028.png)


## Fetch climate data

If you are just starting out with Ecological niche modelling, you can fetch some global climate data from the [worldclim.org](http://worldclim.org/version2) website:


![2018-12-09 06_58_19-worldclim version2 _ worldclim - global climate data](https://user-images.githubusercontent.com/178003/49693596-df441700-fb7f-11e8-9486-afcd07996450.png)

Unless you are working in an environment with limited internet access or your hardware is old, I suggest fetching the "30 seconds" datasets. They will take a while to download, so go and have a cup of coffee while you wait...


![2018-12-09 06_58_24-window](https://user-images.githubusercontent.com/178003/49693595-df441700-fb7f-11e8-9840-a5203034a2fd.png)


If you use this data in a publication, don't forget to be nice and cite WorldClim correctly:


> Fick, S.E. and R.J. Hijmans, 2017. Worldclim 2: New 1-km spatial resolution climate surfaces for global land areas. International Journal of Climatology.


Now extract the climate data into your preferred place on your hard drive. In my examples in this document I will work only with "tmin" (minimum temperature). In practice you should select more / all of the datasets they provide, including the bioclimatic variables.

Once the data are extracted, add the climate layers to your QGIS project

![2018-12-09 07_11_05-_untitled project - qgis](https://user-images.githubusercontent.com/178003/49693656-adcc4b00-fb81-11e8-8aab-c2192a44dcae.png)

I organised mine nicely in groups and subgroups like this:

![2018-12-09 21_38_04-world-openmodeller - qgis](https://user-images.githubusercontent.com/178003/49701975-c7aa7400-fbfb-11e8-9184-9fd597d4af13.png)



# To be continued...
