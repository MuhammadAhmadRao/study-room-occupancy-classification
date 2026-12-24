**Model selected on validation:** Gaussian Naive Bayes (four-class macro-F1 0.983). Its January accuracy was 90.1%.

**Highest January macro-F1:** Decision Tree (0.548, compared with 0.308 for the majority baseline). The largest per-class F1 advantage over Random Forest was for occupancy 2 (0.026 points on the 0–1 scale). Its most frequent mistake was reporting 0 when the true count was 3 (184 readings).

**Possible explanation for Decision Tree:** A short sequence of thresholds can separate combinations of light, motion and other readings. The class-level scores identify where the observed advantage arose. Establishing its cause would require additional recording sessions. The January data cannot establish one-person recall or performance in a different campus room.