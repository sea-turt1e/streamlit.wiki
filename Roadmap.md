It's been incredible to see the Streamlit community rapidly grow since our launch in October 2019. Even more exciting has been to see users build incredible apps, ask (and answer!) meaningful questions daily, send out pull requests, report bugs, dream up features, write articles, produce videos, put up stickers, and [release balloons](https://twitter.com/arnaudmiribel/status/1217010508710191106?s=20)!

Streamlit's incredible growth has been fueled by its amazingly smart community which has always been our best source of ideas. So we'd like to make sure everyone's voices and ideas aren't being lost. As a first step, we're making the Streamlit roadmap public, and soon we’ll also be opening up related specs, designs, and so on. And we're inviting you to contribute to all of it with comments and ideas! Below are the high-level plans for Streamlit as we currently see them. Please let us know what you think in the comments below. If you'd like to read more about the vision component of our roadmap, [here's a forum](https://discuss.streamlit.io/t/the-streamlit-roadmap-big-plans-for-2020/2054/2) topic where we go into more detail.

(The roadmap below was last updated on 2020-04-10)

### 🏁 Completed

Below are some recently-complete projects. For a full list, see [changelog](https://docs.streamlit.io/changelog.html) and [commits](https://github.com/streamlit/streamlit/commits/develop).

* Ability to change page metadata (title, favicon, etc.)
* Support for LaTeX
* Support for emoji shortcodes in Markdown text
* Better errors and tracebacks on st.cache
* Support for hashing any class in st.cache (using hash_funcs keyword) [discuss](https://discuss.streamlit.io/t/help-us-stress-test-streamlit-s-latest-caching-update/1944/10)
* Ability to stop execution at any point with st.stop [[issue 168](https://github.com/streamlit/streamlit/issues/168)]

### 🎉 In Public Preview

These projects are already in Streamlit, but their core feature set has not yet stabilized.

* Ability to upload files with st.file_upload
* Ability to record screencasts from the ☰ menu
* Support for Custom Components [[issue 327](https://github.com/streamlit/streamlit/issues/327)]
* Support for arbitrary HTML and iframes
* Ability to create horizontal layouts with columns and container. [[Specification](https://www.notion.so/streamlit/Try-out-Horizontal-Layout-7b84e7e470644978be1cf8a7d45b6290)]
* Streamlit sharing, the best way to deploy, manage, and share your Streamlit apps with the world. [Sign up now!](https://www.streamlit.io/sharing-sign-up)

### 👷‍ In Development
* Upcoming support for allow-same-origin for custom components
* Starting development for Theming and Dark mode
* Starting development for submit button / forms

### 🤔 In Design

* Layout components such as tabs, modals, right sidebar, and more!


### 🔎 In Research

* Support programmable state


### 🧘 Not Started

* Support for inline text styles [[issue 664](https://github.com/streamlit/streamlit/issues/664)]
* Support for multi-page navigation
* Ability to serve data
* Better support for dashboard use-case
* Better support for realtime control interface use-case
* Ability to change UI theme

# Notes

The normal life of a project looks something like:

* 🧘 Not Started → 🔎In Research → 🤔In Design → 👷‍In Development → 🎉 In Public Preview → 🏁Completed
...but in reality it's much more complex than that! Projects can actually move up and down the list, based on new learnings, etc.

* Items on this list reflect what we're hearing from the community, but it's by no means exhaustive! We try to limit this only to projects that are either large eng efforts, require a meaningful amount of product-thinking, and/or are highly anticipated. We also don't list Streamlit For Teams projects here yet 😃 

* This list is sorted based on a combination of importance to users and implementation complexity.

* We'll soon start adding design docs for all of these items, as they start getting ready for public consumption.
