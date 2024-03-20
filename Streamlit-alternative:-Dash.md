# Dash

So far, a small prototype has been developed with Dash; it allows to switch between the two FOM thanks to a sidebar.

<img src='https://github.com/Salander619/AppStreamlit/assets/78203224/8e44d8c5-99a1-4a61-9746-a9586dc17ba3' width='400' height='300'>

Dash is a framework that allow much more personalization than Streamlit, however, it also require much more code. Many features and widgets are to be recoded in order to be used like the sidebar, widgets, the layout... Also, the callback between widgets and variables must be written by the user.

## Sidebar

```python
SIDEBAR_STYLE = {
    "position": "fixed",
    "top": 0,
    "left": 0,
    "bottom": 0,
    "width": "16rem",
    "padding": "2rem 1rem",
    "background-color": "#f8f9fa",
}

sidebar= html.Div(
    [
        html.H2("Sidebar", className="display-4"),
        html.Hr(),
        html.P(
            "A simple sidebar layout with navigation links", className="lead"
        ),
        dbc.Nav(
            [
                html.Div(
                    dbc.NavLink(page['name'],
                                href=page["relative_path"],
                                active="exact")
                )
                for page in dash.page_registry.values()
            ],
            vertical=True,
            pills=True,
        ),
        html.P("Configure noise budget"),
        html.Div(
            dcc.RadioItems(options=['config 1', 'config 2', 'config 3'],
                           value='config 1',
                           id='control_noise_budget')
        ),
    ],
    style=SIDEBAR_STYLE,
    id="sidebar"
)
```
The result is as follow:

<img src='https://github.com/Salander619/AppStreamlit/assets/78203224/b13871f1-cd8a-4399-b952-9bd1cc021089' width='200' height='400'>

Besides the length of the code, the syntax is less clear than regular python.

## Layout

Contrary to Streamlit, Dash require to create every component then write some code to display them in the layout.
Such code looks like this:
```python
layout = html.Div([
    html.H1('This is my second page'),

    # test access to main page radio button value
    html.Div('The value of the button is:'),
    html.Div(id="value_radio_button"),

    html.Div('This is where the waterfall plot will be displayed'),
    dcc.Graph(figure=fig2)
])
```
The output of this is the above page. 

## Callback functions

With dash, the widgets must be combine with callback functions in order to update variable in the code. For this, we must assign an id the widget and to the variable and link them with a function with the required decorator.
```python
@callback(
    Output('config_noise_budget', 'data'),
    Input('control_noise_budget', 'value')
)
def update_config_noise(value):
    """ Return the value of the noise budget selector """
    return value
``` 
Where ```'config_noise_budget'``` is the id of the radio button and ```'control_noise_budget'``` is the id of the variable that store the output.
 This example is used with the following radio button and the output is displayed in the layout.
![Capture d’écran du 2024-03-19 15-15-35](https://github.com/Salander619/AppStreamlit/assets/78203224/5d55dfbe-24b0-4048-9374-24cf48690f47)
![Capture d’écran du 2024-03-19 15-15-52](https://github.com/Salander619/AppStreamlit/assets/78203224/f898809d-077b-4fb3-92a0-8d4a2d707b61)

Such function are not very complicated but yet is it much more verbose than in Streamlit where a single line of code does the same.
