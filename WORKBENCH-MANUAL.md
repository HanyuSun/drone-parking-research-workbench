Parking Research Workbench

The workbench runs paired parking simulations and replays recorded vehicle trajectories. The bilingual interface opens in English by default and offers a Chinese language switch.

## Requirements and installation

1. Obtain the existing November 25 Parking Research Workbench folder. It should contain `repair_workbench_20261125.html`, `scenes.js`, `analysis.js`, and the `model_repairs_20261125_v4` directory.
2. Extract the update ZIP. Place `bilingual-workbench.html` beside `repair_workbench_20261125.html`.
3. Open `bilingual-workbench.html` in Chrome or Edge. Use **Language** to switch between English and Chinese. The browser can remember the selection when local storage is available.
4. For server-backed saving and report navigation, start the original workbench with its Windows launcher (`启动系统.vbs` or `启动系统.cmd`). Once the server opens, visit `http://127.0.0.1:8766/bilingual-workbench.html`. Check the page's save-service status before starting a run you want to keep.

The update contains the interface and this manual. The original engine, scene files, site imagery, trajectories, and archived reports are separate dependencies. Direct file mode supports simulation and replay. Saving requires the local service.

## Quick demonstration

1. Open **Simulation** and choose **metro**.
2. Click **Load a checked case**, then **Play**.
3. Switch between **Schematic layout** and **Logical graph**. Both views use the same playback time and vehicle state.
4. Select a vehicle to inspect its decisions and available information. The decision table lists the event time, information mode, vehicle, event, affected road or space, and information timestamp.
5. Open **Recorded cases**, choose a trajectory, and click **Play recorded trajectory**. The traces follow individual recorded segments.

## Configure and run a paired simulation

1. Choose a car park and a preset, or set a custom scenario. Available settings include the observation window, seed, initial vacancy rate, arrivals, departures, through traffic and an optional arrival surge.
2. Configure global information coverage, equipped-vehicle share, information content, refresh interval, delay and classification error. Review local visibility and driver preference settings.
3. Click **Run local/global pair** for a single comparison. Use **Run and compare replications** to repeat the experiment over multiple seeds.
4. Use the playback controls to reset, pause or change playback speed. Inspect the decision log and comparison table.
5. Record the car park, preset, overrides, seed, replication count and engine version when describing a run.

Paired runs share the arrival sequence, starting conditions, driver attributes and background traffic. Only designated vehicles in the global-information arm receive the additional information. The simulated vacancy setting applies to the subset of spaces available to the simulator.

## Read the results

- **Completion rate** measures the share of requests that parked before the cutoff. Check the unfinished counts alongside averages.
- **Observation-window completion time** includes all requests under the workbench's cutoff rule. Unfinished requests contribute the remaining observation time. Use this metric for paired comparisons with common arrivals.
- **Completed-vehicle metrics** show driving, waiting and maneuver time, plus driving and destination distances, for vehicles that parked.
- **Destination distance** is a straight-line distance in pixels. **Generalized cost** incorporates a distance preference.
- **P90** describes the upper tail. For a single pair, the interface may report insufficient data for an interval.

## Recorded trajectories and archived runs

In **Recorded cases**, choose a site and a trajectory category such as parking, leaving or other. The site image shows the starting frame. Speed coloring and event markers refer to the selected segment. Automatically extracted tracks may be marked as candidates. Use **Batch reports** to inspect archived runs and interaction examples, including departure blockage and space reselection. Linked legacy reports may use Chinese.

## Save and open an experiment

When the local save service is connected, the workbench saves completed runs under the original project's `experiments/` directory. The run folder contains `run.json`, `trial_metrics.csv` and `report.html`. Trial folders can include `pair.json`, `vehicles.csv`, `decisions.csv` and `trajectories.csv`. Use **Refresh experiment history** in **Batch reports** to find earlier runs.

## Troubleshooting

| Symptom | Check |
| --- | --- |
| Blank map or missing controls | Place the HTML beside the original workbench HTML and check that the original scene and script files are present. |
| Save service unavailable | Start the original Windows launcher and open the bilingual page through the local server. |
| A linked report opens in Chinese | Archived reports are separate pages and may retain their original language. |
| No interval for a single comparison | Run multiple paired replications and keep the scenario settings fixed. |
| A vehicle waits or fails to park | Check the vacancy settings, departure requests, observation cutoff and decision log. |

## Version and research scope

This update uses the November 25 candidate engine. In the 10-minute scenario, searching vehicles are scheduled to enter during minutes 0–4. The interactive simulator compares local and global information. The manuscript's later four-policy experiments require their own frozen runner, revised static graph and configurations. Treat the interactive results as simulations and consult the manuscript for analysis definitions and evidence.
