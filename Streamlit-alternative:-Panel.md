# Panel

Panel is an alternative to Streamlit that can be used in a wide range of application while keeping the tools used as simple as possible.
So far, we have developed a smaller prototype of application:

<img src='https://github.com/Salander619/AppStreamlit/assets/78203224/b8a8f55d-fa15-4bbd-bfa9-addbb3c2fbfc' width='600' height='400'>

## Page creation

The structure off a Panel app is not the same than Streamlit ones; with Panel every page must be a class and must be putted in a dictionary in the main script for being rendered (the location of the pages themselves is not relevant), plus the main script is not a page but a launching code that store the pages and initialize the widgets.
For instance the class of the waterfall plot is as follow:
```python
class PageWaterfall:
    """ init and display the waterfall page """

    def __init__(self):
        """ init the waterfall plot """
        # Create plots
        fn = "data/data_SO2a_snr_waterfall.c0.pkl"

        T = np.load(fn, allow_pickle=True)

        # pylint: disable=unused-variable
        [z_mesh, m_source_mesh, snr_mesh, _, _, _] = T

        sn_cl = np.clip(snr_mesh, 1.0, 4000)
        tickvals = [10, 20, 50, 100, 200, 500, 1000, 4000]
        self.fig2 = go.Figure(
            data=go.Contour(
                x=m_source_mesh[0, :],
                y=z_mesh[:, 0],
                z=np.log10(sn_cl),
                colorbar=dict(
                    title="Signal Noise Ratio",
                    titleside="top",
                    tickvals=np.log10(tickvals),
                    ticktext=tickvals,
                ),
            )
        )
        # update axis of the plot
        self.fig2.update_xaxes(type="log")
        # update title of axis
        self.fig2["layout"]["yaxis"].title = "Redshift"
        self.fig2["layout"]["xaxis"].title = "Total mass"
 
    def view(self):
        """ Diplay the plot in the page """
        return pn.Column("# Page waterfall", pn.pane.Plotly(self.fig2))
```
Here, the attributes are the plotly figures and the method view allow to display it in the layout. The output is the above screenshot.

In the main script, the pages created this way are stored in a dictionnary and can be displayed with a function ```show_page()```

```python
pages = {
    "Page 1": PageWaterfall(),
    "Page 2": PageSensitivity(),
}

def show_page(page_instance):
    """ show the selected page """
    main_area.clear()
    main_area.append(page_instance.view())

main_area = pn.Column(pages["Page 1"].view())
```
The last line set the page to be rendered on the app launch.

## Widget creation and management

Panel layout is organized as a set of column that we can fill with the widget provided by Panel or with text, plot...
The following code allow to create a sidebar with a button for accessing to the pages.
```python
# Define buttons to navigate between pages
page1_button = pn.widgets.Button(name="Page 1", button_type="primary")
page2_button = pn.widgets.Button(name="Page 2", button_type="primary")

# Set up button click callbacks
page1_button.on_click(lambda event: show_page(pages["Page 1"]))
page2_button.on_click(lambda event: show_page(pages["Page 2"]))

# Create the sidebar
sidebar = pn.Column(page1_button, page2_button)
```
As this code is in the main script, it is accessed and displayed by all the pages. If a similar code is runnning on a page, it will be owned by this page only.