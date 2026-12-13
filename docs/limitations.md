# Limitations

This section describes the scope and limitations of the thesis experiments. It should be read alongside the methodology and experimental protocol.

## 1. Dataset and experimental coverage

The principal reported cross-tool experiment uses T1 and T2 as source tools and T3 as the held-out target tool. Results from this setup do not establish that the same performance will hold across every CNC machine, tool geometry, material, cutting condition, or production environment.

## 2. Cross-tool distribution shift

The analysis reports statistically significant distribution shift in all 14 selected features. This indicates that the source and target feature distributions differ in the studied experiment. A threshold that works on the source tools may therefore transfer poorly to the unseen target tool.

## 3. Oracle metrics are not deployable performance

Oracle evaluation uses target labels in its evaluation procedure and is included as a diagnostic comparison. It must not be presented as the performance of a system operating without target labels. Deployable results are the more relevant measure for assessing threshold transfer under the stated assumptions.

## 4. Warm-up calibration assumptions

The warm-up calibration experiments use a small initial set of unlabelled observations from the target tool. This can improve threshold adaptation, but it assumes that such a warm-up period is available and representative enough to support calibration. It is not equivalent to a system that requires no target-tool data.

## 5. Thresholds and operating conditions

The results depend on the selected features, model configuration, thresholding strategy, and experimental conditions in the thesis notebook. A different operating point or cost balance between false alarms and missed detections may lead to different conclusions.

## 6. Research prototype, not production validation

The repository documents an experimental research workflow. It does not establish production readiness, real-time performance, safety certification, or validated integration with industrial CNC equipment. Those claims would require additional testing under representative operational conditions.

## 7. Reproducibility dependencies

Reproduction requires access to the same dataset version and a compatible software environment. Differences in preprocessing, feature extraction, package versions, random seeds, or notebook execution order may affect numerical results.

## 8. Future work

Potential extensions include evaluating more independently held-out tools and operating conditions, validating calibration on additional target tools, examining robustness to changes in machining conditions, and measuring computational cost in a deployment-like environment. These are proposed extensions, not results claimed by the current thesis.
