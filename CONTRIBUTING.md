# Contributing

Bug reports with a small example are the most useful thing you can send.

Before you send a change:

1. Run `blood test`, `blood check` and `blood lint`. Lint may only complain about other packages.
2. Add a test that fails without your change.
3. If it's about questions or changes as text, run the open tests for Cypher too. [tck/README.md](tck/README.md) says how.
4. If it could change the speed, run the speed program from the [README](README.md#speed) before and after, and say what you measured.
5. Write docs and comments in short, plain English.

For something big, open an issue first, so nobody builds it twice.

## When you change what is written to the disk

The layout of a graph has a version, `VERSION` in [storage/open.blood](storage/open.blood). capillary refuses a graph with another one, so an older capillary never misreads what a newer one wrote.

[samples](samples) has a small graph for each layout. The tests there open copies of them, change them, back them up and repair them, and compare everything with the text next to them. They also make the newest one again, and fail when anything in it comes out in another way. Then ask yourself: can a capillary from before still read all that yours writes, and can yours read all that was written before?

If both can, for example because rows are only cut in other places, keep the samples and make one more, like `samples/layout-6-2`. If not:

1. Raise `VERSION`. When there's a new kind of record, add it to the list in [storage/keys.blood](storage/keys.blood), and add something that needs it to `fill` in [samples/main.blood](samples/main.blood).
2. Make a sample of the new layout: `blood run samples.main -- samples/layout-7`.
3. Delete the sample of the layout before. Until version 1.0, a new capillary doesn't have to open the graphs of older ones.

From version 1.0 on, a sample of a layout that is out never changes and never goes away. Those graphs are then brought along when they're opened: in `check_version`, before anything else is read. Write the changed records and the new version in one batch. Then a crash leaves either the graph from before or the new one, and trying again is always fine. Add a test that cuts the power at each step, like those in [storage/crash_tests.blood](storage/crash_tests.blood).

## When Blood gets newer

The files themselves come from `kv`, a package of Blood, and have versions of their own. Blood promises nothing about old files before its version 1.0. So after changing `toolchain` in `workspace.blood` and running `blood pkg update`, run `blood test samples`. If the samples can't be read:

1. Look at what changed in `kv`, above all in `sst` and `wal`. [storage/store_files.blood](storage/store_files.blood), [storage/broken_files.blood](storage/broken_files.blood) and [storage/cut_log.blood](storage/cut_log.blood) read its files themselves, so they have to follow.
2. Set `TABLE_VERSION` in [storage/store_files.blood](storage/store_files.blood) to the version that its tables have now. Then opening an older graph says what the matter is.
3. Repair a copy of each sample, and compare what `save_json` writes with its `content.jsonl`. Older graphs should still come along that way.
4. Make the samples again under the same names. Only the tables in them may be different, and `VERSION` stays as it is.

Don't take an older `kv` instead. It uses hashes from Blood's `std`, and when those change, it doesn't find what is there. For the same reason, nothing that capillary writes to the disk uses them: `stored_hash` in [storage/sealed.blood](storage/sealed.blood) is its own.

## License of your changes

capillary uses the [MIT license](LICENSE). By sending a change, you agree that it's released under it too.
