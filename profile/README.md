<div align="center">

<a href="https://github.com/Kahlus-Technologies">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/kahlus-wordmark-light.svg">
    <img src="assets/kahlus-wordmark-dark.svg" alt="Kahlus Technologies" width="440" />
  </picture>
</a>

<p><strong>When should a closed-loop neurodevice act, and when must it hold back?</strong></p>

Kahlus decides, from EEG and heart signals, when a closed-loop neurodevice should act and when it must hold back, with a guarantee that holds for each person and is proven under leakage-sealed evaluation.

</div>

---

## What we work on

**Sleep stimulation veto.** Closed-loop acoustic stimulation plays sound on slow oscillations during sleep. We forecast scored arousals from EEG and heart signals and veto a stimulus when an arousal is near. On replayed NSRR SHHS and MESA nights, the slow-oscillation trigger fires right before arousals about 4 to 5 times as often as at matched moments. This is a replay measurement. No sound was played.

**Seizure alarm.** The same question in a second setting: an alarm whose catch rate holds for each patient, not only on average across patients.

**Foundation model, judged honestly.** We pretrain EEG and ECG encoders and test them under strictly-future, leakage-sealed evaluation, against simple baselines.

## How we evaluate

- Causal inputs only. No input window overlaps the target.
- Sealed held-out cohorts that are looked at once.
- Guarantees per person, reported with their spread.
- Time-shifted null controls for every effect.

## Status

Kahlus is in research. All results come from recorded public datasets. No stimulation has been delivered to a person. Any human use needs safety review, informed consent and applicable regulatory review first.
