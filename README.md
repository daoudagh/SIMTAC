# SIMTAC — SIMilarity Testing for Access Control

SIMTAC is a Java-based research tool for similarity-driven test case prioritization of access control systems specified in the eXtensible Access Control Markup Language (XACML).

The tool implements the approach presented in [*Similarity Testing for Access Control*](https://doi.org/10.1016/j.infsof.2014.07.003) (Information and Software Technology, 2015), a collaborative research work between ISTI-CNR, Italy, and the SnT Centre of the University of Luxembourg.

**Associated research paper:** [Publisher / DOI](https://doi.org/10.1016/j.infsof.2014.07.003) | [Full-text PDF (IRIS-CNR)](https://iris.cnr.it/retrieve/eb510c5c-7552-4f12-8a36-dde7c31d13d7/prod_354112-doc_165152.pdf) | [BibTeX citation](#research-publication-and-citation).

## Research objectives

SIMTAC aims to improve the effectiveness of access control testing under limited testing budgets by ordering existing XACML test requests so that dissimilar requests are exercised earlier.

The associated study evaluates the ability of similarity-based prioritization to detect faults early, using mutation analysis on six XACML policies of different complexity.

## Main features

- **Simple Similarity:** request-based prioritization independent of the access control policy.
- **XACML Similarity:** prioritization that also exploits the structure and contents of the XACML policy.
- XACML policy and request parsing.
- Experimental components for mutation analysis, fault detection and comparison of prioritization strategies.
- Java Swing graphical user interface.
- Example policy, test requests and corresponding prioritized test suites.

## Repository structure

The original Eclipse project includes the following components (inside `SIMTAC/` if the original archive is extracted without flattening its directory structure):

```text
SIMTAC/
├── src/                  Java source code
├── lib/                  Java dependencies
├── examplePaper/         Example policies and documentation
├── rilasci/              Original distribution archive
│   └── SIMTAC_Ver_1.0.zip
├── .project              Eclipse project configuration
├── .classpath            Eclipse classpath configuration
└── .settings/            Eclipse compiler settings
```

The project contains research code from multiple contributors as well as third-party components.

## Getting started

### Run the original release

1. Extract `rilasci/SIMTAC_Ver_1.0.zip`.
2. Open a terminal in the extracted directory.
3. Run:

```bash
java -jar simtac_ver_1.0.jar
```

4. Select an XACML policy and a directory containing XACML test requests.
5. Choose **Simple Similarity Prioritization** or **XACML Similarity Prioritization**.

The release includes an `example/` directory with a library access control policy, six test requests and sample outputs for both strategies.

### Import the source project into Eclipse

1. Select **File → Import → General → Existing Projects into Workspace**.
2. Select the directory containing the `.project` file.
3. Select the SIMTAC project and complete the import.
4. Configure the installed JDK and Java build path as needed.
5. Run `it.cnr.isti.sedc.simtac.gui.SIMTACMainGui` as a Java application.

The original project targets Java 6. Java 8 is a candidate runtime for recovering the project on modern systems; compatibility with current JDK and Eclipse versions has not yet been verified. The original source and bundled dependencies are provided for research preservation, not as a maintained production security solution.

## Research publication and citation

If you use SIMTAC or its underlying approach in your research, please cite:

Antonia Bertolino, Said Daoudagh, Donia El Kateb, Christopher Henard, Yves Le Traon, Francesca Lonetti, Eda Marchetti, Tejeddine Mouelhi, and Mike Papadakis. **Similarity testing for access control.** *Information and Software Technology*, 58, 355–372, 2015.

- DOI: [10.1016/j.infsof.2014.07.003](https://doi.org/10.1016/j.infsof.2014.07.003)
- Institutional repository: [IRIS-CNR](https://iris.cnr.it/retrieve/eb510c5c-7552-4f12-8a36-dde7c31d13d7/prod_354112-doc_165152.pdf)

```bibtex
@article{BertolinoDaoudagh2015SIMTAC,
  author  = {Bertolino, Antonia and Daoudagh, Said and El Kateb, Donia
             and Henard, Christopher and Le Traon, Yves and Lonetti, Francesca
             and Marchetti, Eda and Mouelhi, Tejeddine and Papadakis, Mike},
  title   = {Similarity testing for access control},
  journal = {Information and Software Technology},
  volume  = {58},
  pages   = {355--372},
  year    = {2015},
  doi     = {10.1016/j.infsof.2014.07.003}
}
```

## Version and contact

- Original software release: **v1.0 (2013)**.
- Original Eclipse project snapshot: January 2014.
- Research publication: 2015.
- Repository contact: [Said Daoudagh](https://github.com/daoudagh), ISTI-CNR.

## Rights and licensing

The project includes contributions from several researchers and third-party libraries. Applicable rights and licenses must be checked before redistribution. This README does not grant a new license to the software or its dependencies.
