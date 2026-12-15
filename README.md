# John Snow's Cholera Map Redesign

An interactive redesign of the 1854 Soho cholera map, exploring the geographical relationship between cholera deaths and public water pumps.

## About

This project revisits John Snow's historical cholera investigation through an interactive map. It makes the distribution of recorded deaths and the locations of public water pumps easier to explore.

## Methodology

- Grouped death records by geographical coordinates, producing 250 mapped locations representing 489 deaths.
- Combined death locations and public water pump coordinates into one dataset.
- Estimated the nearest pump to each death location using straight-line distance.
- Designed the layout in Balsamiq, prepared the map visual in Canva, and built the interactive map in Flourish.

## Design Approach

- Coral-red circles represent cholera death locations.
- Blue markers represent public water pumps.
- Marker size reflects the recorded number of deaths.
- The Broad Street pump is visually emphasised.
- Interactive pop-ups provide location-specific information, including recorded deaths and estimated distance to the nearest pump.

## Tools Used

- **Balsamiq** — Initial layout and wireframe.
- **Canva** — Map visual preparation.
- **Flourish** — Interactive map development.

## Limitations

Nearest-pump distances are geographical estimates based on straight-line distance. They do not establish which pump an individual used or prove the cause of infection. The map is intended to support spatial exploration, not establish individual exposure.

## Project Files

[View Project Files on Google Drive](https://drive.google.com/drive/folders/1V9OnfJF1ypy4d1rFMo8xV7nadrCEq0_z?usp=drive_link)

## Data Sources

| Source | Description |
|---|---|
| [deaths.csv](https://docs.google.com/spreadsheets/d/1Q3aiBGpj3DjZABsB_N3OiP_kBvaLdH4f1VjKoc_M9fs/edit?gid=1158799035#gid=1158799035) | Recorded cholera deaths and their geographical locations. |
| [pumps.csv](https://docs.google.com/spreadsheets/d/1czi2xc1YNswquPrfMp6dCe4diYfJcFkcyRa-akLP9G0/edit?gid=845960591#gid=845960591) | Locations of public water pumps in Soho. |

## References

- [John Snow and Cholera – Royal College of Surgeons](https://www.rcseng.ac.uk/library-and-publications/library/blog/mapping-disease-john-snow-and-cholera/)
