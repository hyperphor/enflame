The block language constitutes a sort of object-oriented query language. linked to an ontology.

Looking to it as a candidate intermediate language for Project Godzilla. Probably not at all what Paul has in mind.

There are several lnaguages here:
- The block structure itself
- Generated Datalog queries
- A textified version [samples where ...]

None of these are quite right, but let's design an edn-ish language that captures what is going on here.

(subjects :where [(= subjects.sex malie)])
And like that.  Closer to the block structure than to the datalog.

Have at it.

Note that the language probably needs to be more powerful than the blocks and support limits, ordering, aggregation

---

# Proposal: an edn query language

A query is a map. The only required key is the entity type, as the first element of a vector.
Attributes are reached by dotted paths that follow the ontology (`subject.sex`, `sample.subject.id`), so joins are implicit and nobody writes a join by hand.

    [entity & clauses]

Clauses (all optional, all keyword-headed):

| clause      | meaning                                                      |
|-------------|--------------------------------------------------------------|
| `:where`    | vector of predicates, implicitly ANDed; `(or ...)`, `(not ...)` allowed |
| `:select`   | attribute paths to return (default: the entity itself)       |
| `:group-by` | paths to group on, used with aggregates in `:select`         |
| `:order-by` | `[path :asc/:desc]` pairs                                    |
| `:limit`    | integer                                                      |

Aggregates in `:select`: `(count)`, `(count-distinct p)`, `(min p)`, `(max p)`, `(mean p)`, `(median p)`.
Predicates: `= not= < > <= >= in between exists? missing? matches`.
A predicate on a to-many path means "some", unless wrapped in `(every ...)`.

Each block in the UI maps to one clause, so the block tree and the text round-trip.
Attribute names below are illustrative, not checked against the schema.

## Examples

1. All subjects.

        [subject]

2. Male subjects (the example from above, with the typo fixed).

        [subject :where [(= subject.sex :male)]]

3. Subjects in one dataset, returning just ids and ages.

        [subject
         :where  [(= subject.dataset.name "Melanoma-PD1")]
         :select [subject.id subject.age]]

4. Samples taken pre-treatment from subjects older than 60. The path through `subject` is the join.

        [sample
         :where [(= sample.timepoint.relative-order 0)
                 (> sample.subject.age 60)]]

5. Subjects who received pembrolizumab or nivolumab.

        [subject
         :where [(in subject.therapy.drug.preferred-name
                     ["pembrolizumab" "nivolumab"])]]

6. Subjects whose tumors carry a BRAF variant and who never received a BRAF inhibitor. `not` over a to-many path means "none".

        [subject
         :where [(= subject.sample.variant.gene.hgnc-symbol "BRAF")
                 (not (= subject.therapy.drug.preferred-name "vemurafenib"))]]

7. Count of subjects per therapy, most common first.

        [subject
         :select   [subject.therapy.drug.preferred-name (count-distinct subject.id)]
         :group-by [subject.therapy.drug.preferred-name]
         :order-by [[(count-distinct subject.id) :desc]]]

8. Mean CD8+ T cell fraction per timepoint, for plotting. Aggregation like this is what the block UI can't express today.

        [measurement
         :where    [(= measurement.cell-population.name "CD8+ T cell")]
         :select   [measurement.sample.timepoint.relative-order
                    (mean measurement.value)]
         :group-by [measurement.sample.timepoint.relative-order]
         :order-by [[measurement.sample.timepoint.relative-order :asc]]]

9. The ten samples with the highest CD8+ T cell count, with their subject.

        [measurement
         :where    [(= measurement.cell-population.name "CD8+ T cell")]
         :select   [measurement.sample.id measurement.sample.subject.id measurement.value]
         :order-by [[measurement.value :desc]]
         :limit    10]

10. Subjects with no clinical observations recorded, or with response missing.

        [subject
         :where [(or (missing? subject.clinical-observation)
                     (missing? subject.clinical-observation.response))]]

11. Clinical trials (by NCT number) that have at least one subject with a sample from a progression timepoint.

        [clinical-trial
         :where  [(= clinical-trial.subject.sample.timepoint.attribute :progression)]
         :select [clinical-trial.nct-number (count-distinct clinical-trial.subject.id)]
         :group-by [clinical-trial.nct-number]]

## Notes

- Example 6 shows the main design question: negation over to-many paths. `(not (= ...))` as "none" is the useful reading, but `(every (not= ...))` is the literal one. Probably worth making `none` an explicit form.
- Compiling to Datalog is straightforward for 1–7 and 9–11. Example 8 needs an aggregation pass, since Datastore-style backends won't do `group-by` natively.
- Paths can get long. A `:let` clause that binds aliases (`:let {s subject.sample}`) would fix that, but it's left out for now.
