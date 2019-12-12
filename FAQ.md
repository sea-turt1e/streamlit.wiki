This FAQ page is a work in progress. Please contribute!

* **Q: How do I set up Streamlit in a virtual environment?**<br />
A: See [[Installing in a virtual environment]]

* **Q: How do I deploy Streamlit on a domain so it appears to run on a regular port (i.e. port 80)?**<br />
A: You should use a **reverse proxy** to forward requests from a webserver like Apache2 or Nginx to the port that your Streamlit app is running on.  You can accomplish this in several different ways.  The simplest way is to [forward all requests sent to your domain](https://discuss.streamlit.io/t/permission-denied-in-ec2-port-80/798/3) so that your Streamlit app appears as the content of your website.  Another nifty and not much more difficult approach is to configure your webserver to forward requests to designated subfolders (e.g. "http://awesomestuff.net/streamlitapp") to different Streamlit apps on the same domain, as in this [example config for Nginx](https://discuss.streamlit.io/t/how-to-use-streamlit-with-nginx/378/7) submitted by a Streamlit community member.
