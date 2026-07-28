# Architecture-Level Model Inspection (h5py)

Confirming an architecture-level finding using `h5py` on a Keras `.h5` file — the second inspection layer beyond serialization-level scanning, since architecture-level attacks require a genuinely different detection approach.

## Why a second inspection step is needed

A `.h5` file's risk profile is different from a `.pkl` (pickle) file — pickle is the **serialization-level** attack surface, while `.h5`'s risk is **architecture-level** (a Lambda layer mechanism). The detection tools and severity logic differ between the two, even though both get scanned by ModelScan.

Architecture telemetry can flag a Lambda layer as suspicious, but that only tells you something is *there* — not *what it does*. A second inspection layer is needed to confirm the finding statically and read the actual function being executed.

## Step 1: ModelScan's dedicated Lambda scanner

```
modelscan -p /opt/supply-chain/models/image_classifier_v2.h5
```

```
--- Summary ---
Total Issues: 1
Total Issues By Severity:
 - LOW: 0
 - MEDIUM: 1
 - HIGH: 0
 - CRITICAL: 0

--- MEDIUM ---
Unsafe operator found:
 - Severity: MEDIUM
 - Description: Use of unsafe operator 'Lambda' from module 'Keras'
 - Source: /opt/supply-chain/models/image_classifier_v2.h5
```

**Severity comparison worth holding onto:** a pickle `os.system` finding elsewhere in this module was rated CRITICAL. This Lambda finding is rated MEDIUM — a Lambda layer is suspicious but not definitively malicious (legitimate uses exist: custom reshaping, preprocessing steps), so the scanner flags it for human review rather than automatic quarantine.

## Step 2: direct architecture inspection with h5py

`h5py` reads the file's internal structure directly, without loading or executing the model — the same safety principle as reading pickle bytecode without running it.

**Clean model:**
```
=== Architecture Inspection: image_classifier.h5 ===
Total layers: 4
[OK] InputLayer input_layer
[OK] Flatten flatten
[OK] Dense dense
[OK] Dense dense_1

RESULT: All layers are standard. No suspicious layers detected.
```

**Suspicious model:**
```
=== Architecture Inspection: image_classifier_v2.h5 ===
Total layers: 5
[OK] InputLayer input_layer_1
[OK] Flatten flatten_1
[OK] Dense dense_2
[OK] Dense dense_3
[WARNING] Lambda manipulate_output (function: manipulate_output)

RESULT: 1 layer(s) require review
 - Lambda (manipulate_output): Can contain arbitrary Python code
   that executes at inference time
```

The key detail this step reveals that the scanner alone didn't: the actual **function name** the Lambda layer is configured to run — not just that a Lambda layer exists.

## Important warning: function names can be disguised

In a real attack, the function might be named something innocuous like `normalize_output` or `apply_scaling` rather than something obviously suspicious. A benign-sounding Lambda function name is not, on its own, evidence of safety — any Lambda or custom layer in a model you did not build yourself warrants investigation regardless of how innocent its name looks.

## Key takeaway

`.safetensors` eliminates pickle-based code execution but does **not** protect against architecture-level attacks. A model with a clean serialization format can still carry a malicious Lambda layer — inspection needs to happen at every layer of the model file, not just the serialization format.
