# GALLANT_Thriving_Glasgow_Doughnut_Indicators

This repository contains the code used to calculate and produce the indicators of the [Thriving Glasgow Doughnut](https://www.glasgow-doughnut.co.uk/), developed as part of the GALLANT research programme.

## About

The Thriving Glasgow Doughnut takes the Doughnut Economics framework down to the city level and asks a fundamental question: **How can we meet the needs of all people within the means of our planet?**

It sets out a shared vision for a greener, fairer and more prosperous Glasgow: a city where people, wildlife and ecosystems can all thrive together.

## Indicators and data

The repository contains the code used to process and analyse the underlying datasets and calculate the indicators associated with the Thriving Glasgow Doughnut.

Data sources, processing procedures and indicator calculations are documented in the relevant scripts.

Further details on individual indicators, their interpretation and the wider framework can be found on the [Thriving Glasgow website](https://www.glasgow-doughnut.co.uk/).

Some indicators calculated or explored in the scripts are not included in the published Thriving Glasgow Doughnut. These are marked as **"not included/used in the DD"** and are provided for research and exploratory purposes only.

## Requirements and reproducibility

The code is provided to support transparency and reproducibility of the indicator calculations.

Software requirements, package dependencies and instructions for running the scripts are documented alongside the relevant code.

Each indicator script (`.Rmd` and `.ipynb`) runs independently and outputs a `.csv` file containing its respective indicators. To generate the complete set of indicators, all individual scripts must first be executed separately, followed by running `GALLANT_Indicators_Glasgow_Bind_All.Rmd` to combine all resulting `.csv` outputs into a single consolidated dataset.

Users should consult the individual scripts for details of data inputs, processing steps and outputs.

## Data availability

The indicators draw on a range of datasets from national and local government, public agencies, research surveys and other data providers. The sources used include:

- **Copernicus** - satellite data.
- **Scottish Air Quality monitoring network** - air quality monitoring data.
- **UK Government (Defra)** - air pollution data.
- **Scottish Government** - Scottish Household Survey, school leaver statistics, school leaver destination statistics, vacant and derelict land statistics, and Recorded Crime in Scotland statistics.
- **Glasgow City Council** - Glasgow Household Survey, Local Nature Conservation Sites data, local election results and Open Space data.
- **Scottish Environment Protection Agency (SEPA)** - water classification data.
- **Scottish House Condition Survey** - housing condition data.
- **Home Analytics** - housing data.
- **Ordnance Survey** - MasterMap Greenspace and MasterMap Topography data.
- **NHS Greater Glasgow and Clyde** - Adult Health and Wellbeing Survey.
- **UK Government** - renewable energy statistics.
- **National Records of Scotland** - healthy life expectancy statistics.
- **NatureScot** - Site Condition Monitoring data and peatland condition and restoration data.
- **UK Department for Work and Pensions (DWP) and Office for National Statistics (ONS)** - relevant administrative and statistical data.
- **Annual Survey of Hours and Earnings (ASHE)** - earnings data.
- **Google Environmental Insights Explorer** - tree canopy data.
- **Scotland's Soils** - peatland mapping data.
- **UK Centre for Ecology & Hydrology (UKCEH)** - land-cover data.
- **Forest Research** - urban tree data.

Links to download the relevant datasets and information on how to access them are provided within the individual scripts. Please refer to the relevant script for details of the data sources, download links, access requirements and any applicable licensing or usage restrictions. The availability and accessibility of individual datasets may vary.

## Funding

This work forms part of the **GALLANT research programme (Glasgow as a Living Lab Accelerating Novel Transformation)**, funded by UK Research and Innovation (UKRI) through the Natural Environment Research Council (NERC).

## Related resources

- [Thriving Glasgow Doughnut](https://www.glasgow-doughnut.co.uk/)
- [GALLANT research programme](https://www.gla.ac.uk/research/az/sustainablesolutions/ourprojects/gallant/)

## License

Please refer to the repository's LICENSE file for information on the terms under which the code can be used, modified and redistributed.

### Third-party data licensing

This repository does not redistribute any underlying raw datasets. All external datasets accessed via links in the scripts remain subject to their respective providers' terms of use and licenses, which include:

- **Open Government Licence (OGL v3.0)** — applies to most UK Government, Scottish Government, Glasgow City Council, SEPA, NatureScot, NRS, ONS, and Forest Research datasets.
- **Copernicus Open Access Data Policy** — applies to Copernicus satellite data.
- **Creative Commons (CC BY)** — applies to UKCEH and Google Environmental Insights Explorer datasets.
- **Restricted / End User Licences (EUL)** — applies to safeguarded survey microdata (e.g., Scottish Household Survey, Scottish House Condition Survey, NHSGGC Adult Health and Wellbeing Survey) accessed via the UK Data Service or data controllers.
- **Proprietary / Academic Licences** — applies to Ordnance Survey MasterMap (accessed via PSGA/Edina Digimap) and Home Analytics data.

Users are responsible for complying with the licensing and registration requirements of each data provider before downloading or using the datasets.
