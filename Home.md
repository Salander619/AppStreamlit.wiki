# Application structure

The application is structured as follow, a script called ``` main.py ``` contains the code of the home page and is the entrance point for the application. The others pages are located in a folder ```pages```, we can access them through the sidebar.
The folder images contains the images loaded by the app.
The folder notebooks contains the notebook version of the FOM.
The file requirements.txt contains every dependencies required by the application, this file can be used by a user to set up an environment able to run the app but is also used by Streamlit cloud to get all the required dependencies.

# The pages

## The home page 
The home page display a png picture that sum up every field covered by the LISA project and will serve as inspiration for the future interface. 

<img src='https://github.com/Salander619/AppStreamlit/assets/78203224/15c68c45-ea43-4c68-9a1e-9074ee027d3b' width='600' height='400'>

## The sensitivity curves

The first page display the sensitivity curves; the user can modify the theoretical mission duration with the slider located in the sidebar and choose to add to the display the galactic binaries available in the multiselect widget also located in the sidebar.

<img src='https://github.com/Salander619/AppStreamlit/assets/78203224/8175c205-4551-4f59-8ba7-79297095731c' width='600' height='400'>

<img src='https://github.com/Salander619/AppStreamlit/assets/78203224/39f5595c-4ccf-4a29-889a-c8622333a79b' width='600' height='400'>

## The waterfall plot

The second page display the waterfall plot; the user can toggle two noise configurations with the radio button in the sidebar. 

<img src='https://github.com/Salander619/AppStreamlit/assets/78203224/925f28cd-d783-454a-8b89-b3136d303301' width='600' height='400'>

## The notebooks

For both pages, a notebook version is available. The button located at the end of the pages link to nbviewer to visualize them, it is also possible to download them through the website.

<img src='https://github.com/Salander619/AppStreamlit/assets/78203224/4281ea2b-161a-46b1-b96d-ff3671e4b7d7' width='600' height='400'>

# Availability and usage

The working demo can be accessed at <https://appapp-oh2r8mbnt58dfttv2vnchz.streamlit.app/>.
It is also possible to download the source code through this repository, to setup the environment of the app, install the requirements.txt file with :
```bash
pip install -r requirements.txt
```
To launch the app locally, run the following command:
```bash
streamlit run main.py
```



