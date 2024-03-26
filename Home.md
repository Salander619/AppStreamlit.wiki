# Application structure

The application is structured as follow, a script called ``` main.py ``` contains the code of the home page and is the entrance point for the application. The other pages are located in a folder ```pages```; we can access them through the sidebar.
The folder images contain the images loaded by the app.
The folder notebooks contain the notebook version of the FOM.
The file requirements.txt contains every dependency required by the application, this file can be used by a user to set up an environment able to run the app but is also used by Streamlit cloud to get all the required dependencies.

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
# Application code

## Main.py

The main.py file is the entry point of the application. In it we set up the page configuration, we define the title, icon of the tab... This step is required for every Streamlit page.

```py
#### main init
app_title = "FOM display facility"
im = Image.open("images/lisa.ico")
st.set_page_config(page_title=app_title, page_icon=im, layout="wide")
```
Also, in this file we manage the pages and sections of the application. We use a function show_pages() in which we define a list of pages and sections in order to structures them and name them in the navigation bar.
```py
# pages and sections gestion
show_pages(
    [
        Page("main.py", "Home page"),
        Section(
            name="SO1: Study the formation and evolution of compact binary stars and the structure of the Milky Way Galaxy"  # pylint: disable=line-too-long
        ),
        Page("pages/sensitivity_plot.py", "Sensitivity"),
        Section(
            name="SO2: Trace the origins, growth and merger histories of massive Black Holes"  # pylint: disable=line-too-long
        ),
        Page("pages/waterfall_plot.py", "Waterfall"),
    ]
)
```

## Pages

Every file located in the pages folder is identified by Streamlit as a page to render. 
A page begin with the management of the title as for the main page. For a page to be recognized as a page defined is the main script, we use the function


The plot is rendered with a Streamlit method, in our case we use plotly so it is the following that is used: 
```py
st.plotly_chart(fig2, theme=None, use_container_width=True)
```

At the end of each page, we create a button that links to nbviewer with
```py
url_link = "https://nbviewer.org/github/Salander619/AppStreamlit/blob/main/notebooks/waterfall_plot.ipynb"

st.link_button("View as a notebook", url_link)
```
In the case of the waterfall_plot notebook.

As Streamlit rerun the page with every widget update, there is some process that we might want to execute only once like data loading. This can be done with the Streamlit feature cache_data wich allow to store the result of functions.
This feature is used with the decorator st.cache_data before the function.
```py
@st.cache_data
def load_data(path_to_file):
    """load the datafile"""
    return np.load(path_to_file, allow_pickle=True)
```

## ConfigManager.py

The class ConfigManager allows to share the display parameters between the pages and to manage them with widget located in the sidebar.
The parameters are shared with a Streamlit feature called session_state; it allows to store variables between reruns in a dictionary. The variables are identified with a key, once it is created we can modify the value as with a regular dictionary. Besides, we can pass the key to a widget in order to modify the variable with it.
To add a widget to the sidebar, we simply use st.sidebar before calling the widget.

```py
class ConfigManager:
    """Setup the configuration throught st_session_state"""

    def __init__(self, name_fom, use_noise_config, use_duration_config):
        self.name = name_fom

        self.use_noise_config = use_noise_config
        self.use_duration_config = use_duration_config

    def display_config(self):
        """display the configuration and modification widget"""
        st.session_state.update(st.session_state)

        if self.name == "Home":
            return

        st.sidebar.header(self.name + " configuration")

        # initialisation for first run
        if "noise_budget" not in st.session_state:
            st.session_state["noise_budget"] = "redbook"
        if "duration" not in st.session_state:
            st.session_state["duration"] = 4.0

        # setup noise config
        st.sidebar.radio(
            "Select your noise configuration",
            ["redbook", "scird"],
            key="noise_budget",
            disabled=not self.use_noise_config,
        )

        # setup mission duration
        st.sidebar.slider(
            "duration in year ?",
            min_value=1.0,
            max_value=10.0,
            step=0.5,
            key="duration",
            disabled=not self.use_duration_config,
        )
```

# Alternatives

Many other Python based framework exist; if Streamlit provide a very simple syntax and allow fast prototyping, it has some flaws.
Many comparisons between frameworks can be found online, so far, we have seen these ones (however we did not try all frameworks presented here):

*[Comparison Streamlit/Dash (in french)](https://docs.kanaries.net/fr/topics/Streamlit/streamlit-vs-dash)*

*[Streamlit vs Dash vs Shiny vs Voila](https://www.datarevenue.com/en-blog/data-dashboarding-streamlit-vs-dash-vs-shiny-vs-voila)*

*[Streamlit vs Anvil vs Panel vs Gradio vs Dash](https://anvil.works/articles/4-alternatives-streamlit)*

*[Comparison between Streamlit and Panel](https://medium.com/@pYdeas/panel-streamlit-3-key-differences-dc03e221bbb7)*

*[Comparison between Streamlit and Solara](https://itnext.io/webapps-in-python-with-solara-a-streamlit-killer-ab6fcc7bf5d7)*

*[Quick overview and comparison between many frameworks](https://metaperl.github.io/pure-python-web-development/intro.html)*

Plus, *[Streamlit official list of alternatives for deployment structure](https://discuss.streamlit.io/t/streamlit-deployment-guide-wiki/5099)*