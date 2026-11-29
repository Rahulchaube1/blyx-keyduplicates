<img src="assets/logo.png" width="112" height="112" alt="Blyx penguin matching two identical keys in a database tray.">

# KeyDuplicates

Find repeated primary-key occurrences in an offline table export. This Blyx library is part of the databases and migrations collection.

A child reference can look valid while the parent key is duplicated. Check uniqueness and referential integrity before a bulk import. [PostgreSQL, unique and foreign key constraints](https://www.postgresql.org/docs/current/ddl-constraints.html)

<!-- blyx-repository-traffic -->
[![GitHub views, clones, stars and forks for blyx-keyduplicates](https://raw.githubusercontent.com/Rahulchaube1/blyxxxx/refs/heads/codex/github-traffic/cards/blyx-keyduplicates.svg)](https://github.com/Rahulchaube1/blyxxxx/blob/codex/github-traffic/README.md#blyx-keyduplicates)

## Install and run

Install [Blyx 0.2.1](https://www.blyx-lang.space/download) with a Rust toolchain and host linker for native builds.

```sh
git clone --depth 1 --branch v0.1.0 https://github.com/Rahulchaube1/blyx-keyduplicates.git
cd blyx-keyduplicates
blyxc native-run example.blyx
blyxc native-run tests.blyx
```

[Run the editable browser example](https://www.blyx-lang.space/play?example=package-keyduplicates) · [Package page](https://www.blyx-lang.space/packages/keyduplicates) · [Handbook](https://doc.blyx-lang.space/guide/dunlin)

## Import the module

Run this in the directory containing your application's entry file.

```sh
git clone --depth 1 --branch v0.1.0 https://github.com/Rahulchaube1/blyx-keyduplicates.git vendor/keyduplicates
```

```blyx
use vendor::keyduplicates::keyduplicates;

fn main() {
    let keys = [1, 2, 1, 1];
    let result = keyduplicates_count(keys);
    if len(result) == 0 { println!("invalid"); return; }
    let mut i = 0;
    while i < len(result) {
        println!(at(result, i));
        i += 1;
    }
}
```

Expected output

```text
2
2
2
```

## API

`keyduplicates_count(keys)`

Returns [duplicate rows beyond first occurrence, first duplicate row, unique keys]. Uses pairwise comparison on a small batch. Invalid arguments and nonfinite results return an empty vector. Integers carried in numeric vectors use the exact range from −(2^53−1) to 2^53−1.

| Argument | Domain |
| --- | --- |
| keys | Vector of values, each a exact signed integer |

## In use

[Dunlin](https://github.com/Rahulchaube1/blyx-dunlin) uses this module to audit a table export for duplicate parents and orphaned child rows.

## Verification and contributions

The regression suite in [tests.blyx](tests.blyx) checks the example, boundary cases and invalid inputs. Include a short reproducer and your compiler version in [an issue](https://github.com/Rahulchaube1/blyx-keyduplicates/issues). The source is dual-licensed under [MIT](LICENSE-MIT) or [Apache-2.0](LICENSE-APACHE). Read the [artwork notice](assets/NOTICE.txt) for credits.

## Connect with Rahul Chaube

[Portfolio](https://www.rahulchaube1.com/) · [GitHub](https://github.com/Rahulchaube1) · [LinkedIn](https://www.linkedin.com/in/rahulchaube1) · [Hugging Face](https://huggingface.co/oncody) · [X](https://x.com/RahulChaube_) · [EverestQ](https://www.everestqai.com/) · [Contact](https://www.rahulchaube1.com/contact)

[Blyx website](https://www.blyx-lang.space/) · [BlyxTorch](https://www.blyx-lang.space/packages/blyxtorch) · [Handbook](https://doc.blyx-lang.space/) · [Community](https://www.blyx-lang.space/community)

Support Rahul’s open-source work through [GitHub Sponsors](https://github.com/sponsors/Rahulchaube1) or [Buy Me a Coffee](https://buymeacoffee.com/rahulchaube).
