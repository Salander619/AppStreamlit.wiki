# Solara

Solara is a Streamlit alternative based on the React technology and the Python library Ipywidget. This framework aim to allow the creation of complex and personalizable applications while remaining easy to handle. We can say that the aim of Solara is to have the upsides of both Dash and Streamlit.

A page in Solara is a function located in a file and marked with the decorator ```@solara.component```. In the page function, we can call the widget provided by Solara, like buttons, sliders, text zone... 
An example of Solara page applied to the first plot of the sensitivity curves could be:
```python
mission_duration = solara.reactive(5.0)

@solara.component
def Page():
    """ Page of the sensitivity curves """
    ### data init
    # verification GB reader
    input_gb_filename = "data/VGB.npy"

    gb_config_file = np.load(input_gb_filename)
    nb_of_sources = len(gb_config_file)
    gb_out = np.rec.fromarrays(
        [np.zeros((nb_of_sources, 1)),
        np.zeros((nb_of_sources, 1)),
        np.zeros((nb_of_sources, 1))],
        names=["freq", "sh", "snr"]
    )

    list_of_names = gb_config_file["Name"]

    list_of_names_opt = list_of_names
    list_of_names_opt = np.append("select all",list_of_names_opt)

    list_of_sources = []
    list_of_amplitude = []

    with solara.Sidebar():
        solara.Head('Configuration')

        solara.SliderInt(
            'duration in year ?',
            min=1.,
            max=10.,
            step=0.5,
            value=mission_duration,
        )

    tdi2=True
    display_mode = "x unified"

    ####### prepare the data
    #noise
    
    ### the code for data preparation goes here (same as Streamlit)

    ####### display the sensitivity curve
    vf= []
    vy = []

    for vgb in gb_out:
        vf.append(float(vgb["freq"]))
        vy.append(float(np.sqrt(vgb["freq"] * vgb["sh"])))

    ## end of fake data

    fig = go.Figure()

    ### code for plot creation here

    solara.FigurePlotly(fig)
```
The result is as follow:

<img src='https://github.com/Salander619/AppStreamlit/assets/78203224/7d160b9a-7f09-494c-99d3-f66dec93bbb2' width=500 height=300>

The code of the sidebar is fairly simple, it only requires to use ```with solara.Sidebar():``` to indicate what we want in the sidebar.

For the widgets, we can access to the return value by creating a global variable called a reactive variable in solara with the syntax ```mission_duration = solara.reactive(5.0)``` and passing this variable to the widget to update it.
```python
solara.SliderInt(
    'duration in year ?',
     min=1.,
     max=10.,
     step=0.5,
     value=mission_duration,
)
```
<img src='https://github.com/Salander619/AppStreamlit/assets/78203224/a64bc346-2bc1-4941-821e-2d4ccbdcbc22' width='400' height='200'>


The structure off the app is also quite simple; all the pages are located in a folder, to launch a multipage app we only have to use the command 
```bash
solara run ./pages
```
Where ```pages`` is the name of the folder. Solara provide a navigation bar to navigate between pages. 

<img src='https://github.com/Salander619/AppStreamlit/assets/78203224/2181cbc2-d692-4662-bb09-9733d7619756' width='600' height='150'>

By default located in the upper side of the screen but this can be modified.


