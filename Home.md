This application display news previews from [News API](https://newsapi.org/) in responsive fasion.
The home page looks like this.

<table>
<tr>
<td>On large screen</td>
<td>On mobile screen</td>
</tr>
<tr>
<td><img src="https://raw.githubusercontent.com/Perajit/news-vue/docs/docs/news-vue_md_home.png" ></td>
<td><img src="https://raw.githubusercontent.com/Perajit/news-vue/docs/docs/news-vue_xs_home.png" ></td>
</tr>
</table>

## Editing / Detail View
Each headline preview displays title, description, published date and 2 action buttons for editing title or viewing detail

![](https://raw.githubusercontent.com/Perajit/news-vue/docs/docs/news-vue_xs_edit.png) ![](https://raw.githubusercontent.com/Perajit/news-vue/docs/docs/news-vue_xs_detail.png)

Note that editing is only last until the list is reloaded.

## Search
User can search for top headlines matching with keyword. The search will be done on typing keyword (debounced by 1 second).

![](https://raw.githubusercontent.com/Perajit/news-vue/docs/docs/news-vue_xs_home_search.png)

## Filter
User filter search result to display only headlines from selected sources.
If any filter is selected, there will be a green badge the filter button.
Note that the filter will be reset once the data is reloaded (by changing keyword or settings).

![](https://raw.githubusercontent.com/Perajit/news-vue/docs/docs/news-vue_xs_filter.png) ![](https://raw.githubusercontent.com/Perajit/news-vue/docs/docs/news-vue_xs_filter_apply.png)

## History
Displays list of previously viewed headlines up to 20 items. Each item is linked to the url of the news.

![](https://raw.githubusercontent.com/Perajit/news-vue/docs/docs/news-vue_xs_history.png)

## Settings
By default, the list is queried by default settings (API keys, country).
But user can also customize settings using Settings button on the right of app bar.

![](https://raw.githubusercontent.com/Perajit/news-vue/docs/docs/news-vue_xs_settings.png)

## Theme Switching
User can swith theme between light and dark by clicking Theme button left to Setting button.

<table>
<tr>
<td>Light (default)</td>
<td>Dark</td>
</tr>
<tr>
<td><img src="https://raw.githubusercontent.com/Perajit/news-vue/docs/docs/news-vue_xs_home.png" ></td>
<td><img src="https://raw.githubusercontent.com/Perajit/news-vue/docs/docs/news-vue_xs_home_dark.png" ></td>
</tr>
</table>