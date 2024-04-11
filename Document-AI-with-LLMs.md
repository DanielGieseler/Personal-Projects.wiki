This project is about applying LLMs linguistic proficiency to the domain of Document AI, particularly the task of Table Understanding.

Therefore, this project lives in the intersection of two areas of research. One is LLM augmentation, for which this project is a case-study of how to integrate LLMs with domain-specific ontologies. The other is Table Understanding, for which this project is a demonstration of a new powerful method for determining the logical structure of data-tables. The context for the two areas are discussed in the first and second sections, respectively. In the third section, the one of the prompts are shown for illustration.

## LLM reasoning with domain-specific ontologies

Here we are interested in LLMs as problem-solvers. The essencial observation is that LLMs are excelent at solving simple problems. They possess an unprescedented and powerful form of common sense which allows them to stablish the correct "associations" to solve simple problems. Yet, they lack an equally powerful reasoning which would allow them to break down complex tasks into the simpler ones. This ability is at the core of problem-solving we observe in humans. All this potential has lead to a new resarch area on augmenting LLMs by symbolic systems, that iteratively prompt LLMs, gradually working up to complex solutions.

The research on augmenting LLM is chasing after the next sparks of AGI, meaning, in this case, the creation of trully general problem-solvers. But, from what is known about human reasoning, some sort of recursiveness of information processing is necessary. And although the augmentations are emulating precisely that, it is likely that significant improvements will only come with deeper changes at the very architecture of the neural networks.

However, there is still great economic impact to be had with current generation of LLMs. But, at the current state, the most value would come from highly specialized LLM-systems. This project follows this path by arguing for ontologies. Particularly, domain-specific ontologies that would greatly constraint and simplify the behavior required from LLMs. This means creating prompts that force the LLM to reason about pre-defined categories and in pre-defined steps, which are known to be relevant to a specific domain. But, thanks to LLMs linguistic proficiency, it can all be defined at a high level of abstraction, just like humans when following job protocols.

The constrast, the generalist apporach expects LLMs to figure out all the relevant categories and reasoning steps for specific domain on their own. We are simply not there yet.

## Table Understanding


Inside a document there could many different entities: paragraphs, header, footers, bullet lists, but one that is specially hard are tables. That is because there is relevant information not only in the text itself, but also in the geometry of text layout. Then, how to extract all the information in a structured manner?For it, the canonical work of Hurst (2001) is the go-to reference to this day to break down the 5 steps:
1. Location: detect table boundaries within a document.
2. Segmentation: extract table grid (rows, columns, cells).
3. Functional Analysis: assign roles to table parts (e.g. header, entities, footer).
4. Structural Analysis: identify relationship between these parts (e.g. header hierarchies).
5. Interpretation: link parts of the table to entities in the world.

<p align="center">
  <img src="https://github.com/DanielGieseler/Personal-Projects/wiki/Media/tu.png" alt="Image 1" width="60%">
</p>

These steps move tables between stages increasing structure. At first, tables are embedded in raw documents. Through Location (1) and Segmentation (2), their physical structure can be extracted. This is already well stablished in cloud solutions - Azure Form Recognizer and Amazon Textract. Through Functional (3) and Structural (4) Analysis, the table logical structure can be extracted, making it storeable as database table or dataframe. This is the least developed part of the whole process because it requires a strong contextual understanding of text that have only been shown recently with LLMs. Finally, the fifth step is traditionally done using knowledge graphs, but it could also be supplemented by LLMs, though this step is not the focus of this project.


## Prompt

At this point, the tables have already been processed in the cloud to its physical structure, represented as an HTML table, which is placed at the tpo of the prompt. Notice how the main categories to reason about a table are already pre-defined, as well as the process of discriminating between them. The LLM is led step-by-step, solving each simple problem at a time, which makes it MUCH more reliable.

```
"""
<_HTML_TABLE_>
"""
You will make the functional analysis of the HTML data-table above. Starting from the physical structure (composed of rows,
columns, and spanning cells), you will determine the logical structure (composed of header, entries, and other).

["Preliminary_Analysis"]
For every row in the HTML table, classify it as containing information about one of three categories:
- entry
	- can be complete or partial (divided among rows)
	- the first columns can be row-spanning, which is the stub.
	- the last entry row can be cut/incomplete due to page break.
- header
	- usually at the top rows of the table, before entries.
	- can contain: simple attributes, composite attributes, stub header.
- other
	- a super-row that spans across the table.
	- can be: footer; title; caption; notes.

["Header_Analysis"]
Recapitulate every row that were classified as header by listing it in order.
Then, decide the range of rows of the header of the table. If multiple headers, choose the first one.

["Entries_Analysis"]
Recapitulate every row that was classified as entry by listing it in order.
Then, consolidate every entry, enumerating it with made-up indexes (1,2,3...) and deciding its range of covered rows.
Aggregate rows according to the SMALLEST semantically coherent entry.
Attention to not over aggregate rows by the row-spanning cells of the stub.

{
	"Preliminary_Analysis":{
		"entry_type":<describe>, // what are the entries being listed
		"row_count": <total_amount_of_rows>,
		"rows":{
			// list all 'tr' rows, ordered by the tag attribute 'i' (index)
			<index>: <entry | header | other>
			// ...
		}
	},
	"Header_Analysis":{
		"list_of_header_rows":[<row_index>, ...], // ordered
		"header_row_range":[<start_row>, <end_row>]
	},
	"Entries_Analysis":{
		"list_of_entries_rows":[<row_index>, ...], // ordered
		"entries":{
			<made_up_index>:[<start_row>, <end_row>],
			// ...
	}
}

Restrictions:
- Strictly adhere to the JSON schema.
- Include only requested information.
- Your response should consist solely of the completed JSON.
- Fill data in the placeholders <>.
- Complete the analysis, regardless of size.
```