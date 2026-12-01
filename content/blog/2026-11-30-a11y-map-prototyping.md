---
title: "Prototyping keyboard accessibility for web maps"
date: 2026-11-30
teaser: "Exploring several concepts for enabling the querying of geographic data using the keyboard."
tags:
  - Frontend
  - Design
  - Web Mapping
  - Prototyping
  - A11Y
---

{% from "components/callout.njk" import callout %}

<figure>
{% image 'a11y-map-00.jpg', 'A web application with an interactive map of New York City vehicle collisions and City Council Districts with a 9x9 grid and popover overlaid on top of the map. One of the grid cells near the center of the grid is focused. The popover has a heading of "select feature" with a sub-heading of "total: 5". It lists two selected City Council Districts and three selected vehicle collision reports. Other user interface elements overlaid on the map include zoom buttons, a search box, and a layers list with vehicle collision reports and City Council Districts.' %}
  <figcaption>One of the early prototypes I developed for making interactive web maps keyboard accessible with the ArcGIS JS SDK. © Esri.</figcaption>
</figure>

## Introduction

Last year I was fortunate enough to assist with research for keyboard accessible web maps at [Esri][Esri] (where I'm currently employed) through creating a set of web prototypes using the [ArcGIS JavaScript SDK][JS SDK] and [SvelteJS][Svelte]. This month the production version of this feature landed in the [5.2 release][5.2 release post] of the SDK. You may read more about the keyboard accessibility feature in a separate Esri blog post, [Navigate Maps Your Way: New Keyboard Accessibility Features][Navigate Maps Your Way: New Keyboard Accessibility Features].

This post discuss the problem of keyboard accessibility in web maps, why it was important to solve, and how the prototypes I developed helped inform the final productionized feature that was just released in the ArcGIS JS SDK.

**Desclaimer**: the concepts and intellectual property described in this post are copyrighted by and belong to Environmental Systems Research Inc (Esri). The views I've expressed in this post are my own and do not represent those of Esri.

## Accessibility in Web Maps

In my personal opinion, I believe it's fair to say that interactive, geographic web maps as we think of them today were most likely not originally designed with people with disabilities in mind. Perhaps it stems from traditional cartographic design being a primarily visual medium (although braille maps do exist).

Generally speaking, web maps have been most usable by people who have the ability to use a mouse to interact with them and who are sighted. Although it's true that web maps may have descriptive text associated with them as an alternative to viewing them, I believe that is a questionable equivalent experience given the rich capabilities of most web maps and web mapping applications. Whether the descriptive text provides an equivalent experience depends on the context of where and how the map is being used, how information dense it is, and whether it is receiving real time updates to its underlying data, to name just a few ways in which a plain text description may not be equivalent.

For people who are unable to use a mouse or other pointer device, interacting with web maps is most likely not possible if that is the only way one may interact with them. **By including keyboard support for interactions such as navigation and querying what is on the map, we enable the map to be accessible to a wider audience.** This is especially important when it comes to clicking or querying things on the map, which is a fundamental interaction design pattern of web maps. In modern web maps, people who rely on the keyboard to navigate web applications are typically left out of this experience.

There are plenty of other issues pertaining to the accessibility of web maps such as use of color alone to convey meaning, ensuring sufficient color contrast, and their compatibility with assistive technologies such as braille displays and software such as screen readers, voice control, and screen magnification. While addressing all of these accessibility and their related usability issues in the domain of web maps are very important, it would be a hefty endeavor to attempt to solve for them all in a single research project. I'm also not considering how "AI" tools such as Large Language Models (LLMs) may or may not solve these issues as it's also out of scope for this post.

While it is next to impossible to make something 100% accessible for everyone, we can do our best to follow guidelines and standards such as [WCAG][WCAG] to ensure what we build is accessible to a wider audience. This guiding principle is what lead the keyboard accessibility research for web maps in the ArcGIS JS SDK.

{%- set calloutContent %}
Pssst, for an interesting take on the topic of accessible web maps, be sure to check out [Audium][Audium], an accessible interactive mapping platform _developed by and for_ people with vision impairments and other disabilities (no affiliation with Esri).
{%- endset %}

{{ callout("FYI", calloutContent) }}

## Two Concepts for User Testing

Long before I contributed prototyping work, the very talented and thoughtful UX/UI designer [Klara Schmitt](https://portfolio.klaraschmitt.com) had conceptualized, researched, and mocked two different user interface concepts for keyboard accessible maps. We referred to these concepts as "Square" and "Grid" for lack of more imaginative naming conventions. Klara was interested in A/B testing the two concepts to determine which users might prefer. While we were primarily interested in testing the concpets with 2D maps, we knew it would be worthwhile to test them with 3D maps since the ArcGIS JS SDK supports both 2D and 3D experiences. Demonstrating that the Square and Grid concepts worked in both 2D and 3D would be helpful for persuading the ArcGIS JS SDK engineering team to take on this work and productionize it.

In both concepts the end goal is to enable keyboard users to query features overlaid on the map, excluding querying the underlying "base map" (a base map consists of contextual information on the map such as roads, landmarks, bodies of water, buildings, political boundaries, populated places, etc). A single "feature" could be almost anything in one or more data layers that have been added by the map's author, such as a point of interest, locations of farmers markets, 311 service requests, or other types of geographic data. This included all types of geometries that are common in geospatial data (e.g. points, lines, and polygons).

It's worth mentioning that prior to this research the ArcGIS JS SDK already supported some keyboard interaction out of the box. This included map navigation, e.g. using the arrow keys to pan the map in four directions and the plus and minus keys to zoom in and out. The popover that displays results of queried or selected features was already keyboard navigable as well. This meant that we could focus the prototypes' interaction design on querying features on the map without having to implement additional but related keyboard functionality.

### The Square Concept

<figure>
  {% image 'a11y-map-02.jpg', 'Screenshot of the square web map prototype that has a sidebar containing form controls and a list of keyboard shortcuts on the left and a interactive web map on the right with a semi-transparent square on top of it.' %}
  <figcaption>
    The default square overlay state when enabled has a semi-transparent 250x250 pixel square in the center of the map.
    <details>
      <summary>Detailed image description</summary>
      <p>
         The title of the app is "Prototype Map Square". The sidebar contains a sub heading of "Settings" with various form controls that affect how the square behaves when used with the map. There's a switch for turning the square on and off, a color picker for changing the fill color of the square, a slider for changing the square's opacity from 0 to 100%, a slider for changing the square's size from 100 to 500 pixels on a side, and a group of radio buttons for changing how the square queries data on the map spatially. The radio buttons include intersects, contains, and envelope-intersects which are all different types of geospatial operations for determining spatial relationships amongst neighboring features. The following sidebar section is titled "keyboard help" and lists the following keyboard shortcuts: use the arrow keys to pan the map, alt + g to toggle the square overlay on and off, alt + a to hide and show the map controls, spacebar / enter to query the map and open the popover. The map depicts a semi-transparent square overlaid over a map of New York City depicting the locations of vehicle collisions and city council district boundaries. Central Manhattan and part of Queens are overlapping with the 250px square. Other user interface controls on the map include zoom buttons, a layers list, search box, and home button.
      </p>
    </details>
  </figcaption>
</figure>

The "Square" concept overlays a square shape with a semi transparent fill color in the middle of the map area. When the user performs a query by pressing the space or enter keys, any features overlapping with it are displayed in a popover that is displayed on top of the map. Focus is moved to the popover after the query is performed so that the user may navigate the query results which are presented in a list along with the number of results. Selecting a list item updates the popover's content to show available attribute information about that feature.

Adjacent to the map in a sidebar we included settings for configuring the overlay. These settings would eventually be configurable in different ways in the ArcGIS JS SDK itself, but for the user testing we wanted to make them prominent so that is was more obvious to testers that they could adjust them.

Settings included:

- a toggle switch for enabling and disabling the overlay
- a color picker for changing the square overlay's fill color
- a slider for changing the overlay's transparency (between 10% and 50%)
- a slider for changing the overlay's size (100 to 500 pixels on a side)
- a group of radio buttons for changing the spatial query method from intersection, contains, or envelope-intersects (defaults to intersection)

Below the settings in the sidebar we included a list of keyboard shortcuts:

- up, down, left, right arrow keys pan the map
- alt + g keys toggle the square overlay on and off
- alt + a keys toggle hiding other map user interface components
- spacebar or enter keys preforms a query

### The Grid Concept

<figure>
  {% image 'a11y-map-01.jpg', 'Screenshot of the grid web map prototype that has a sidebar containing form controls and a list of keyboard shortcuts on the left and a interactive web map on the right with a grid overlaid on top of it.' %}
  <figcaption>
    The default grid overlay state when enabled has its center grid cell active using the oreo focus indicator.
    <details>
      <summary>Detailed image description</summary>
      <p>
         The title of the app is "Prototype Map Grid". The sidebar contains a sub heading of "Settings" with various form controls that affect how the grid behaves when used with the map. There's a switch for turning the grid on and off, a color picker for changing the color of the grid lines, a slider for changing the grid's opacity from 0 to 100%, a slider for changing the grid's density from 3 to 15 (rows and columns), checkboxes for using an "oreo" style focus indicator and whether to invert its colors, and a group of radio buttons for changing how the grid queries data on the map spatially. The radio buttons include intersects, contains, and envelope-intersects which are all different types of geospatial operations for determining spatial relationships amongst neighboring features. The following sidebar section is titled "keyboard help" and lists the following keyboard shortcuts: use the arrow keys to navigating the grid, alt + g to toggle the grid on and off, alt + a to hide and show the map controls, spacebar / enter to query the map and open the popover, up & down arrow keys to navigate the popover's content, spacebar to select an item in the popover, and escape to close the popover. The map depicts a 9x9 grid overlaid over a map of New York City depicting the locations of vehicle collisions and city council district boundaries. The center most grid cell is highlighted using a oreo focus indicator, which happens to be over midtown in Manhattan. Other user interface controls on the map include zoom buttons, a layers list, search box, and home button.
      </p>
    </details>
  </figcaption>
</figure>

The "Grid" concept involves overlaying a uniform grid on the map area and enabling users to navigate the grid using the arrow keys, similar to a spreadsheet. The active grid cell is used to query features within the map area that overlaps with it. One key difference from the square concept is that when the space or enter keys are pressed we first display a popover with two buttons for allowing the user to query the map or zoom to the active grid cell 's map area. When querying the map, any features overlapping with the active grid cell are included in a popover that is displayed on top of the map.

Similarly to the Square prototype, we included settings for configuring the overlay in a sidebar adjacent to the map. Again, we intended that these settings would eventually be configurable in different ways in the ArcGIS JS SDK itself, but for the user testing we wanted to make them prominent so that is was more obvious to testers that they could adjust them.

Grid settings included:

- a toggle switch for enabling and disabling the grid overlay
- a color picker for changing the color of the grid overlay's lines
- a slider for changing the grid line transparency (between 10% and 100%)
- a slider for changing the grid density (3x3 up to 15x15 rows and columns)
- a group of radio buttons for changing the spatial query method from intersection, contains, or envelope-intersects (defaults to intersection)
- a checkbox for whether to use an [oreo focus indicator][oreo] for the active grid cell
- a checkbox for whether to invert the oreo focus indicator's colors

Below the grid settings in the sidebar we included a list of keyboard shortcuts:

- up, down, left, right arrow keys change the active grid cell
- alt + g keys toggle the grid overlay
- alt + a keys toggle hiding other map user interface components
- spacebar or enter keys preforms a query using the active grid cell's map area

## The Prototypes

I developed a total of eight stand alone prototypes, each of which were available for testing by users at distinct URLs. These prototypes included both the Grid and Square concepts, using both a local dataset of vehicle collisions and a pre configured web map hosted on ArcGIS Online, and both 2D and 3D maps.

The prototypes (concept, map type, dataset):

1. Square 2D map with local dataset
2. Square 2D map with webmap
3. Square 3D map with local dataset
4. Square 3D map with webmap
5. Grid 2D map with local dataset
6. Grid 2D map with webmap
7. Grid 3D map with local dataset
8. Grid 3D map with webmap

Again, we were primarily interested in testing the concepts with 2D maps but felt testing them with 3D would be beneficial for the ArcGIS JS SDK engineering team who would be implementing the production feature. If there were any edge cases that came up with 3D it would be beneficial to know in advance so that the ArcGIS JS SDK engineering team could address them.

{%- set calloutContent %}
One of the additional benefits of prototyping with web technology is that not only do you gain insights into issues around usability, but technical learnings that benefit the production implementation of a feature.
{%- endset %}

{{ callout("FYI", calloutContent) }}

### Keyboard Query Workflow

I've included screenshots of the keyboard query workflow for the Grid prototype only since a similar workflow was used for the Square prototype.

<figure>
  {% image 'a11y-map-01a.jpg', 'A screenshot of the web map portion of the Grid map prototype. A 9x9 grid overlay is visible above the map with the center most grid cell being the active grid cell.' %}
  <figcaption>
    The grid prototype's map state prior to the user hitting the enter or spacebar key shows the active grid cell indicated by a black and white "oreo" focus indicator in the center of the grid.
  </figcaption>
</figure>

<figure>
  {% image 'a11y-map-03.jpg', 'A screenshot of the map part of the grid map prototype. A small popup has the options list records, and zoom to location. The first option has keyboard focus.' %}
  <figcaption>
    A popover is displayed before querying the map that gives the user the option to either query the map or zoom the map to the active grid cell's geographic extent. This popover was not included in the square prototype.
  </figcaption>
</figure>

<figure>
  {% image 'a11y-map-04.jpg', 'A modal dialog with the heading Confirm List Records and body text of Warning there are 63 total features in this area. Zoom in to reduce the number of results, or proceed to view all features. There are buttons for closing the modal dialog, proceed, and exit. The modal displays over the map area with the rest of map dimmed.' %}
  <figcaption>
    When a user attempts to query a map area that has over 50 features in it we display a warning in a modal asking them to confirm or zoom in further to query fewer features. They may either proceed or cancel the query request.
  </figcaption>
</figure>

<figure>
  {% image 'a11y-map-04a.jpg', 'Screenshot of the map portion of the Grid prototype with a popover above the map that contains a title of "Select Feature" and sub title of "Total: 63". Keyboard focus is on the popover close button. In the body of the popover are two lists, one titled "City Council Districts" listing six different city council districts and another list titled "Vehicle Collision reports with the address of a single vehicle collision. A vertical scrollbar is visible indicating that more vehicle collision features are available to browse.' %}

  <figcaption>
    After querying the map a list of queried features are displayed in a popover. Keyboard focus is moved to the popover.
    </figcaption>
</figure>

<figure>
  {% image 'a11y-map-05.jpg', 'Screenshot of the map portion of the Grid prototype with a popover above the map that displays the details for a single selected vehicle collision feature. In the body of the popover the feature\'s attribute field names and values are displayed such as "on_street_name: 2 Ave", "borough: Manhattan", "zipcode: 10028". At the top of the popover are forwards and backwards buttons for paging through the queried results list and the text "62 of 63". Keyboard focus is on a "go back" button prior to the title text "On Street Name: 2 Ave Cross Street Name: [blank]". There is also a "zoom to (feature)" button and a close button.' %}

  <figcaption>
    Selecting an individual feature from the queried feature list results displays its attributes in the popover. The user may page through queried results, navigate back to the queried feature list, or close the popover using the keyboard.
  </figcaption>
</figure>

### Technical Details

Both the square and grid overlays were implemented by rendering a custom HTML Canvas layer in the web map's container above all other map layers. Using [Svelte Kit][Svelte Kit], [Calcite web components][Calcite], TypeScript, and CSS I created reusable Svelte components and other modular code that is shared among the eight different prototypes to reduce the overall amount of code that is required for each prototype. I leveraged existing functionality in the ArcGIS JS SDK's [FeatureLayer][FeatureLayer] to [query features][FeatureLayerCreateQuery] that overlapped with the geographic area of the square or active grid cell by first transforming the pixel coordinates to geographic coordinates. The popover component is then programatically opened and populated after a query has successfully resolved. Keyboard focus is programatically moved to the popover when opened and then back to the map container when the popover is closed to enable browsing the query results without having to manually tab to the popover.

## User Testing Results

The [productionized version][Navigate Maps Your Way: New Keyboard Accessibility Features] of the keyboard query feature uses the Square concept. The feature is referred to as a ["focus region"][Focus Region] and can be toggled on and off via a keyboard shortcut by the user or programatically by the developer. Based on user testing research, the Square concept was preferred over the Grid concept primarily due to its simplicity compared to the Grid concept. For example, navigating the Grid using the arrow keys conflicts with the existing map panning interaction using the arrow keys. When the grid is enabled the map is not able to be panned using the keyboard whereas the when the Square is enabled the user may still pan the map.

The focus region uses a "oreo" style outline with no fill color color. The outline colors and stroke width may be customized by the developer using CSS custom properties. The [oreo focus indicator technique][oreo] works rather well for maps that may contain a plethora of colors and dense information that changes as the user interacts with the map. Since either pure black or white will contrast strongly with any neighboring color, the focus region will remain discernable.

Enabling support for panning the map with more sensitivity using the keyboard was another outcome of the research. Keyboard users complained that the existing keyboard map panning using the arrow keys moved the map area too much and wanted the ability to pan the map more incrementally. Using the `Alt` / `Option` modifier key with the arrow keys allows for more granular panning of the map area which solved this issue for keyboard users. Conversely using the `Shift` modifier key with the arrow keys allows for panning the map further than using the arrow keys alone.

Testers expressed annoyance when they encountered the warning message in the modal dialog when a query returned over 50 results. As a result, this warning message was moved to the popover's content when a Feature Service's "max record count" property is exceeded. The warning message states only the maximum number of records have been displayed in the popover and advises users to refine their query by zooming, panning, or filtering.

Changing the spatial query method did not seem to be of importance for the majority of testers so this option ended up not being configurable in the production focus region feature. The focus region's query method is similar to that of a [`hitTest`][hit test] in the ArcGIS JS SDK which uses a intersection spatial query to find overlapping features from available layers.

## Future Thinking

Klara and I are interested in improving the overall interactive web map user experience for assistive technology users. However, for the sake of getting an important accessibility improvement into the ArcGIS JS SDK in a timely manner, Klara and others involved in this project decided focusing solely on keyboard accessibility was a pragmatic first step. We knew that trying to solve for both keyboard users and assistive technology users would be a very large undertaking that was likely to push back any incremental progress on accessibility we could make in the near term. Our hope is that in the near future we continue to improve the accessibility of web maps in the ArcGIS JS SDK to make them more usable and useful by a wider and diverse audience.

<!-- links -->

[5.2 release post]: https://www.esri.com/arcgis-blog/products/js-api-arcgis/announcements/arcgis-maps-sdk-for-javascript-whats-new-in-5-2
[Audium]: https://www.audiom.net
[Calcite]: https://developers.arcgis.com/calcite-design-system/components/
[Esri]: https://www.esri.com
[FeatureLayer]: https://developers.arcgis.com/javascript/latest/references/core/layers/FeatureLayer/#FeatureLayer
[FeatureLayerCreateQuery]: https://developers.arcgis.com/javascript/latest/references/core/layers/FeatureLayer/#createQuery
[Focus Region]: https://developers.arcgis.com/javascript/latest/references/core/views/MapView/#focusRegion
[hit test]: https://developers.arcgis.com/javascript/latest/references/core/views/MapView/#hitTest
[JS SDK]: https://developers.arcgis.com/javascript/latest/
[LayerView]: https://developers.arcgis.com/javascript/latest/references/core/views/layers/LayerView/
[oreo]: https://www.erikkroes.nl/blog/the-universal-focus-state/#introducing-the-oreo-focus
[Svelte]: https://svelte.dev
[Svelte Kit]: https://svelte.dev/docs/kit/introduction
[Navigate Maps Your Way: New Keyboard Accessibility Features]: https://www.esri.com/arcgis-blog/products/js-api-arcgis/developers/navigate-maps-your-way-new-keyboard-accessibility-features
[WCAG]: https://www.w3.org/WAI/standards-guidelines/wcag/
