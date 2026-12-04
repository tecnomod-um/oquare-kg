# OQuaRE-KG in OQUO

This folder contains the description of OQuaRE-KG[^oquarekg] with the Ontology QUality Ontology ([OQUO](https://github.com/tecnomod-um/oquo)), so that the results of OQuaRE-KG can be represented as OQUO-compliant RDF, converted to the scale of its quality model and compared or aggregated by characteristic.

Following the architecture of OQUO, OQuaRE-KG is described by two ontologies: a quality model module, with the characteristics of OQuaRE-KG and the scale on which they are assessed, and a framework module, with the metrics of OQuaRE-KG and the conversions of their values to that scale.

```
oquo-core (v2.2.2)                OQUO core: generic vocabulary
   └── oquo-oquarekg-qm (v1.0.0)  OQuaRE-KG quality model
          └── oquo-oquarekg (v1.0.0)   OQuaRE-KG metrics
```

| Ontology | File | IRI | Version IRI |
|---|---|---|---|
| OQuaRE-KG quality model | [`oquo-oquarekg-qm.owl`](oquo-oquarekg-qm.owl) | https://purl.org/oquo-oquarekg-qm | https://purl.org/oquo-oquarekg-qm/v1.0.0 |
| OQuaRE-KG framework module | [`oquo-oquarekg.owl`](oquo-oquarekg.owl) | https://purl.org/oquo-oquarekg | https://purl.org/oquo-oquarekg/v1.0.0 |

Each ontology imports a specific version of the one above it: `oquo-oquarekg` imports `oquo-oquarekg-qm/v1.0.0`, which imports `oquo-core/v2.2.2`. Loading `oquo-oquarekg` is therefore enough to have the whole model.

## The quality model (`oquo-oquarekg-qm`)

The quality model defines the 23 characteristics of OQuaRE-KG, as subclasses of `qm:QualityCharacteristic`: 7 characteristics, refined into 16 subcharacteristics through `qm:hasSubCharacteristic`.

| Characteristic | Subcharacteristics |
|---|---|
| Compatibility | Interoperability |
| Functional adequacy | Clustering, Inference, Provenance, Trustworthiness, Understandability |
| Maintainability | Reusability |
| Operability | Licensing |
| Reliability | Accessibility |
| Structural | Consistency, Formalisation, Interpretability, Redundancy, Structural accuracy, Syntactic validity |
| Transferability | Versatility |

It also defines the scale on which they are assessed, `oquo-oquarekg-qm:OquareKGFiveCategoriesScale`: an ordinal scale with five categories (`OquareKGCategory1` to `OquareKGCategory5`), from 1 (not acceptable) to 5 (exceeds the requirements), as in OQuaRE.

## The framework module (`oquo-oquarekg`)

The framework module defines the 28 metrics of OQuaRE-KG and, for each of them:

- the subcharacteristics of the quality model that it measures (`oquo:measuresCharacteristicPositively`);
- its raw scale, on which OQuaRE-KG gives its values (`oquo:RawScale`): a ratio scale for 25 metrics and a nominal scale with the categories `true` and `false` for the 3 boolean metrics (valid format, human-readable license and machine-readable license);
- the conversion of its raw scale into the five categories of the quality model: an `oquo:CardinalToOrdinalScaleConversion` for the ratio scales, which maps intervals of values to categories, and an `oquo:NominalToOrdinalScaleConversion` for the boolean metrics, which maps `true` to category 5 and `false` to category 1.

It also defines the software agent of OQuaRE-KG (`oquo-oquarekg:oquarekg-software-agent`), to which the results of its evaluations are attributed.


## License

Both ontologies are distributed under the [MIT License](../LICENSE).

[^oquarekg]: [Juanes-Cortés, B., Mulero-Hernández, J., & Fernández-Breis, J. T. (2026). OQuaRE-KG: an OQuaRE inspired framework for knowledge graph quality assessment. 1st International Workshop on Quality in Large Language Models and Knowledge Graphs (QuaLLM-KG)](https://ceur-ws.org/Vol-4192/QuaLLM_KG-paper2.pdf)