# Decision: how many passages ask sends
Choice: 5
Why: k5 found the expected section for every question (hit_rate 1.0) while k3 missed one (hit_rate 0.86), and both runs abstained whenever they should (abstain_share 1.0), so the fifth passage is worth the longer prompt.
Runs compared:
- k3: hit_rate 0.86, abstain_share 1.0, marked_right_share 1.0
- k5: hit_rate 1.0, abstain_share 1.0, marked_right_share none
Written: 2026-12-18T17:03:32Z
