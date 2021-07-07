Streamlit's incredible growth has been fueled by its amazingly smart community which has always been our best source of ideas. So we'd like to make sure everyone's voices and ideas aren't being lost. We share Streamlit's public roadmap and continue to get community feedback on specs, designs, and so on through our [forum](https://discuss.streamlit.io/), Github and community outreach.  Below are the high-level plans for Streamlit as we currently see them. 

(The roadmap below was last updated on 2021-07-07)

### 🏁 Completed

Below are some recently-complete projects. For a full list, see [changelog](https://docs.streamlit.io/changelog.html) and [commits](https://github.com/streamlit/streamlit/commits/develop).

* Support for Custom Components (launched July 2020)
* Support for `allow-same-origin` in Custom Components (launched December 2020)
* A new and improved `st.file_uploader` (launched October 2020)
* Ability to change page metadata (title, favicon, etc.) (launched August 2020)
* Ability to stop execution at any point with st.stop (launched August 2020)
* Support for arbitrary HTML and iframes (launched October 2020)
* [Theming and Dark mode](https://blog.streamlit.io/introducing-theming/) (launched March 2021)
* Support for Tooltips with input widgets (launched March 2021)
* Support for grouping widgets together for batched updates, aka [st.form](https://blog.streamlit.io/introducing-submit-button-and-forms/) (launched April 2021)
* Support for [Session State](https://blog.streamlit.io/session-state-for-streamlit/) (launched July 2021)

### 🎉 In Public Preview

These projects are already in Streamlit, but their core feature set has not yet stabilized.

* Ability to create horizontal layouts with columns and container. (launched October 2020)
* We released Streamlit sharing, the best way to deploy, manage, and share your Streamlit apps with the world. [Sign up now!](https://www.streamlit.io/sharing-sign-up)  (launched October 2020) 

### 👷‍ In Development

* Streamlit for Teams, the enterprise version of Streamlit sharing.
* Improvements to DataFrame serialization performance by migrating to PyArrow
* New functions to improve the dashboarding experience: `st.card`(Card containers) and `st.dial`(Display Metrics)


### 🤔 In Design

* Ability to display editable code blocks in apps (great for tutorials!)
* Ability to download data from apps


### 🔎 In Research

* Support for multi-page navigation
* A new and improved next generation `st.cache`

### 🧘 Not Started

* Improvements to the Mobile Experience


# Notes

The normal life of a project looks something like:

* 🧘 Not Started → 🔎In Research → 🤔In Design → 👷‍In Development → 🎉 In Public Preview → 🏁Completed
...but in reality it's much more complex than that! Projects can actually move up and down the list, based on new learnings, etc.

* Items on this list reflect what we're hearing from the community, but it's by no means exhaustive! We try to limit this only to projects that are either large eng efforts, require a meaningful amount of product-thinking, and/or are highly anticipated. We also don't list Streamlit For Teams projects here yet 😃 

* This list is sorted based on a combination of importance to users and implementation complexity.
