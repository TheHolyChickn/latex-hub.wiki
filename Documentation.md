# Library

The Library is similar to a citation manager, but has the benefit of being fully integrated into LaTeX Hub. It stores "library entries", which can be anything from articles on arXiv to physical books. In this section of the documentation, we detail the various things one can do with the Library.

## Library Entries

A library entry encodes the information from a book, paper, article, report, or other form of text-based media. Library entries are saved at `$CONFIG_DIR/library.json`. A typical library entry will look as follows:
```json
        {
            "id": "arxiv:0905.0465",
            "entry_type": "article",
            "source": "arxiv",
            "title": "On the Classification of Topological Field Theories",
            "authors": [
                "Jacob Lurie"
            ],
            "date": {
                "year": 2009,
                "month": null,
                "day": null
            },
            "abstract": "This paper provides an informal sketch of a proof of the Baez-Dolan cobordism hypothesis, which provides a classification for extended topological quantum field theories.",
            "publication_info": "",
            "tags": [
                "tqft",
                "cobordism-hypothesis"
            ],
            "personal_notes": "i have totally read this paper trust me",
            "status": "finished",
            "bibtex": "@book{Lurie2009,\n  title={On the Classification of Topological Field Theories},\n  author={Jacob Lurie},\n  year={2009},\n  eprint={0905.0465},\n  archivePrefix={arXiv},\n}",
            "web_link": "https://arxiv.org/abs/0905.0465",
            "arxiv_id": "0905.0465",
            "local_path": "/home/hyperion/Documents/Library/0905.0465_On_the_Classification_of_Topological_Field_Theories.pdf",
            "key_items": [
                {
                    "type": "theorem",
                    "title": "Cobordism Hypothesis for Framed Manifolds",
                    "tags": [
                        "cobordism-hypothesis",
                        "framed",
                        "tqfts"
                    ],
                    "number": "2.4.6",
                    "page": 43,
                    "id": "key_1755157282991"
                },
                {
                    "type": "theorem",
                    "title": "Cobordism Hypothesis for (X, ζ)-Manifolds",
                    "tags": [
                        "tqfts",
                        "cobordism-hypothesis"
                    ],
                    "number": "2.4.18",
                    "page": 46,
                    "id": "key_1755158959005"
                },
                {
                    "type": "theorem",
                    "title": "Cobordism Hypothesis for G-Manifolds",
                    "tags": [
                        "tqfts",
                        "cobordism-hypothesis"
                    ],
                    "number": "2.4.26",
                    "page": 47,
                    "id": "key_1755158992086"
                }
            ],
            "bibtex_key": null,
            "related_entries": [
                "manual:model-categories-1755148127370",
                "manual:higher-topos-theory-1755206239554"
            ]
        },
```
Most of the fields here are self-explanatory. This entry was created using our [arXiv api fetcching](#ArXiv Api Fetching) procedure, as opposed to fully manually inputting each field.

## ArXiv Api Fetching