List of methods taken from [Itertools trait 0.6](https://docs.rs/itertools/0.6.0/itertools/trait.Itertools.html). For each method, leave some notes about how it might be done or if it makes any sense at all. Eventually these should move to proper issues, in which case it can be checked with a link to the issue instead. If you think a method makes no sense in parallel, move it to the bottom category ("inapplicable in Rayon").

### Uncategorized

- [ ] `fn interleave`
- [ ] `fn interleave_shortest`
- [ ] `fn intersperse`
- [ ] `zip_longest`
- [ ] `zip_eq`
- [ ] `batching`
- [ ] `group_by`
- [ ] `chunks`
- [ ] `tuple_windows`
- [ ] `tuples`
- [ ] `tee`
- [ ] `step`
- [ ] `map_results`
- [ ] `merge`
- [ ] `merge_by`
- [ ] `kmerge`
- [ ] `kmerge_by`
- [ ] `cartesian_product`
- [ ] `coalesce`
- [ ] `dedup`
- [ ] `unique`
- [ ] `unique_by`
- [ ] `peeking_take_while`
- [ ] `take_while_ref`
- [ ] `tuple_combinations`
- [ ] `combinations`
- [ ] `pad_using`
- [ ] `flatten`
- [ ] `with_position`
- [ ] `next_tuple`
- [ ] `find_position`
- [ ] `dropping`
- [ ] `dropping_back`
- [ ] `collect_vec` -- meh (nmatsakis)
  - (cuviper) I do use this sometimes to be lazier about type ascription.  Plus, it pairs decently with `collect_into` that also targets `Vec`.
- [ ] `set_from`
- [ ] `join`
- [ ] `format`
- [ ] `format_with`
- [ ] `fold_results`
- [ ] `fold_options`
- [ ] `fold1`
- [ ] `fold_while`
- [ ] `sorted`
- [ ] `sorted_by`
- [ ] `minmax`
- [ ] `minmax_by_key`
- [ ] `minmax_by`

### Done

- [x] `foreach` -- [#23](https://github.com/nikomatsakis/rayon/pull/23) added `for_each`
- [x] `while_some` -- [#315](https://github.com/nikomatsakis/rayon/pull/315) with unordered semantics
- [x] `partition_map` -- [#326](https://github.com/nikomatsakis/rayon/pull/326)

### Inapplicable in Rayon