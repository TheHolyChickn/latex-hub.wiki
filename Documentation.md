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
                }
            ],
            "bibtex_key": null,
            "related_entries": [
                "manual:model-categories-1755148127370",
                "manual:higher-topos-theory-1755206239554"
            ]
        },
```
Most of the fields here are self-explanatory. This entry was created using our [arXiv api fetching](#arxiv-api-fetching) procedure, as opposed to fully manually inputting each field. This means that some fields are formatted differently than they would be if we had manually inputted the data, which we detail below. We also detail the fields that we believe are *not* self-explanatory.
- `id`: Fetching from the arXiv uses the arXiv identifier, whereas manual input generates a different id of the form "manual:model-categories-1755148127370`, where the numbers at the end are a randomly generated string to ensure ids are unique.
- `entry_type`: can be `article`, `book`, `paper`, `lecture-notes`, or `other`.
- `source`: `arxiv` if implemented using arXiv fetching, otherwise `manual`.
- `publication_info`: information on where the article was published. Used for generating the BibTeX citation.
- `tags`: used in [searching](#searching) to filter articles.
- `status`: can be set to `to-read`, `reading`, or `finished`.
- `bibtex`: automatically generated using available data.
- `web_link`: automatically set to arXiv link if fetched from arXiv.
- `arxiv_id`: automatically input by fetching from the arXiv. Can be added manually for manual entries.
- `local_path`: path to pdf file on disk. There is an option to automatically download the file from arXiv if fetching data from arXiv, which automatically sets this parameter as described in [the section on arXiv fetching](#arxiv-api-fetching).
- `key_items`: a list of [key items](#key-items). The data associated to each key item is described in [the section on key items](#key-items).
- `bibtex_key`: the citation key that you call with `\cite`. If left blank, defaults to first author's last name + year.
- `related entries`: ids of other library items which are related.


## Adding an Entry


## ArXiv Api Fetching

When adding an entry, one has the option to bypass needing to fill in most of the required data, provided the text they need is on the arXiv. 


## Key Items

## Searching

## ArXiv Plugin

In Gilles Castel's [fourth blog post](https://castel.dev/post/research-workflow), he shows a browser plugin he coded, which integrates the arXiv with his library system by adding a button to the arXiv which downloads the paper he is looking at, and opens it in his pdf viewer. This is obviously a great idea, so we coded a Firefox extension which accomplishes the same.