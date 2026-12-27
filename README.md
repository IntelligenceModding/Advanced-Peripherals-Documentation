# Advanced Peripherals Documentation

<center>

[![Project](https://img.shields.io/badge/Project-2E9CFF?style=for-the-badge&logoColor=white&logo=Github)](https://github.com/IntelligenceModding/AdvancedPeripherals)
[![Discord](https://img.shields.io/discord/734726882058174486?label=Discord&style=for-the-badge&color=7289da&logoColor=white&logo=Discord)](https://discord.intelligence-modding.de/)

</center>

This is the source of the documentation for Advanced Peripherals.  
The documentation is built with [Zensical](https://zensical.org).  
I recommend using Zensical if you want to contribute, but you do not need to.

## Site
The docs can be viewed at:  
https://docs.advanced-peripherals.de/  

# Contributing

If you want to contribute, fork this repository then in your fork make changes to the file you want to edit or add new files. Once you have made the changes make a pull request to contribute your changes to this repository. You can use Zensical if you want to see your changes live; you will need [Python](https://www.python.org/downloads/) (3.12+) to get it running.

## Setup with Poetry
You will need to install [Poetry for Python](https://python-poetry.org/docs/) to use this setup.  
Install dependencies by running:
~~~zsh
poetry install
~~~
:warning: *Make sure you are in the folder with the `pyproject.toml` file*

Once dependencies have been installed you can serve the docs locally to view your changes:
~~~zsh
poetry run zensical serve
~~~
Click the URL in your terminal to open the docs in your browser.

---

## Setup with Pip
If you have Python installed on your machine you will have pip installed.  
Install the necessary dependencies by running:
~~~zsh
pip install -r requirements.txt
~~~
:warning: *Make sure you are in the folder with the `requirements.txt` file*

Once dependencies have been installed you can serve the docs locally to view your changes:
~~~zsh
zensical serve
~~~
Click the URL in your terminal to open the docs in your browser.
