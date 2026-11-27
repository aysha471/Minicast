# MiniCast 

**A minimal AI weather emulator (CNN) trained on ERA5 — with a skill benchmark and a toy climate-attribution experiment.**

MiniCast trains a small convolutional neural network to push the weather forward in time using low-resolution ERA5 reanalysis data — a miniature of large AI weather models such as GraphCast and Pangu-Weather. It is built to *understand* how data-driven weather models work and how they connect to climate-change attribution.

> ⚠️ A learning / portfolio project, not a research-grade model. The data is coarse (64×32 global grid) and the network is tiny, so it runs in minutes on free Google Colab.

## Why this project
Most "AI weather" demos stop at predicting the next frame. MiniCast adds two research-flavoured steps:
1. A skill benchmark** against a persistence baseline, tracked across forecast lead times.
2. A toy climate-attribution experiment** (present-day vs pre-industrial world).

## Data
ERA5 reanalysis (ECMWF), via the open [WeatherBench2](https://weatherbench2.readthedocs.io/) 64×32 archive. Variable: 2 m temperature, daily, 2015–2020. Streams from the cloud — no download needed.

## Method
- Input: temperature map on day *t* → Target: the **change** to day *t+1* (residual learning).
- Model: a small CNN (4 conv layers), predicts the next-day map.
- Forecasts made by **autoregressive rollout** (feeding predictions back in).

## Results

**Beats the persistence baseline (day-ahead):**
| Model | RMSE (K) |
|---|---|
| MiniCast (residual CNN) | **2.00** |
| Persistence ("tomorrow = today") | 2.10 |

**Skill holds across the forecast horizon** — MiniCast stays below persistence at all lead times:

![Skill vs lead time](forecast%20lead%20time.png)

**Multi-day forecast (autoregressive rollout):**

![Forecast rollout](aggressive%20forecast.png)

**Toy climate-attribution experiment** — response to +1 K initial warming (South Asia mean: **+1.00 K**), with small regional modulation strongest at high latitudes:

![Attribution map](final.png)

## Limitations
Very coarse resolution (no extremes captured); single variable; tiny model; the warming response is near-uniform (a larger model would capture richer, spatially-varying responses).

## Future work
More variables and levels; circular longitude padding; a UNet; comparison against a physics model (e.g. WRF) for selected events.

## Credits
Data: ERA5 (ECMWF) via WeatherBench2. Built by **Aysha Riham TK** as a learning project in AI for weather & climate.

## License
MIT
