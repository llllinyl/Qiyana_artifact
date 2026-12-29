This is an Rust implementation of the Qiyana scheme, introduiced in "Qiyana: Enabling Boolean Queries for Oblivious Document Ranking and Retrieval".

# Build
To build and run this code, we need some environmental needs and adjustments.

1. Run `sudo apt-get update && sudo apt-get install -y build-essential` to ensure an up-to-date environment.
2. Our code is under Rust, so we need to install Rust compiler by `curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh` and `sudo apt install cargo`.

In our implementation, the Rust version should be 1.91.1 to support TFHE. If you have an older version installed, you can update it using the command `rustup install 1.91.1`.

# Project Structure
The project consists of three main protocol implementations:

1. **Baseline** - Baseline implementation

2. **BaselineH** - Baseline implementation with fixed-length hashing

3. **Qiyana0** - Communication-friendly

4. **Qiyana1** - Computation-efficient

Each implementation includes:

1. A simulation mode for testing and benchmarking

2. A client-server interactive implementation for real-world usage

# Database
We use the English Wikipedia document dump of 1 December 2025 (`https://dumps.wikimedia.org/enwiki/20251201/enwiki-20251201-pages-articles-multistream.xml.bz2`) as our source corpus. All articles are first extracted using the open-source WikiExtractor tool (`https://github.com/attardi/wikiextractor`). 

From this set, we randomly select a subset of documents subject to file size constraints using `python extract_docs.py <wiki_folder> <output_folder> --start-index <start_index>` and `python random_select_with_size_range.py <input_folder> <output_folder> --total-files <input_number> --select-count <output_number> --min-size <min_size> --max-size <max_size> --seed 42 --verify`. Moreover, we can use `python generate_database.py` to expand the seed corpus.

Finally, we generate keyword sets for the selected documents using three preprocessing scripts: `select_keyword_set.py`, `tfidf_processor.py`, and `find.py`. Due to file size limitations, we are providing a 16K example here that includes `keyword.txt` and compressed `tf-idf.txt`.
# Running Tests
## Protocol Simulations
Run simulation tests for each protocol implementation:
```
# Baseline simulation
RUSTFLAGS="-C target-cpu=native" cargo test --release -- --nocapture baseline::baseline_sim::test_baseline_simulate

# Qiyana0 simulation
RUSTFLAGS="-C target-cpu=native" cargo test --release -- --nocapture qiyana0::qiyana0_sim::test_qiyana0_simulate

(Compress rank ciphertext vector)
RUSTFLAGS="-C target-cpu=native" cargo test --release -- --nocapture qiyana0::qiyana0_sim::test_qiyana0_zip_simulate

# Qiyana1 simulation
RUSTFLAGS="-C target-cpu=native" cargo test --release -- --nocapture qiyana1::qiyana1_sim::test_qiyana1_simulate
```

Note that, we use 
```
let input_message = match num {
  0 | 1 | 2 | 3 | 4 | 6 => 1u64,
   _ => 0u64,
};
```
to generate the ranking vector for simplicity because these six words in the TF-IDF matrix can cover all the positive words used in our test. In real-world scenarios, the vector needs to be modified based on the query terms.

## Utility Modules
Test the supporting modules:
```
# Bloom Filter tests
RUSTFLAGS="-C target-cpu=native" cargo test --release -- --nocapture utils::bloomfilter

# Decomposition tests
RUSTFLAGS="-C target-cpu=native" cargo test --release -- --nocapture utils::decomposition
```

# Running Client-Server Interactive Mode
## Baseline Protocol
1. Start the server:
```
RUSTFLAGS="-C target-cpu=native" cargo run --release --bin baseline_server
```
2. Start the client:
```
RUSTFLAGS="-C target-cpu=native" cargo run --release --bin baseline_client
```

## BaselineH Protocol
1. Start the server:
```
RUSTFLAGS="-C target-cpu=native" cargo run --release --bin baselineh_server
```
2. Start the client:
```
RUSTFLAGS="-C target-cpu=native" cargo run --release --bin baselineh_client
```

## Qiyana0 Protocol
1. Start the server:
```
RUSTFLAGS="-C target-cpu=native" cargo run --release --bin qiyana0_server
```
2. Start the client:
```
RUSTFLAGS="-C target-cpu=native" cargo run --release --bin qiyana0_client
```

To compress a rank ciphertext vector, modify lines 93, 211 and 215 in `qiyana0_client.rs`, as well as the comments on lines 287–295 and 313 in `qiyana0_server.rs`.

## Qiyana1 Protocol
1. Start the server:
```
RUSTFLAGS="-C target-cpu=native" cargo run --release --bin qiyana1_server
```
2. Start the client:
```
RUSTFLAGS="-C target-cpu=native" cargo run --release --bin qiyana1_client
```

## Other
Also, we provide direct shell script invocation, with results saved to two text files in the same directory.
```
cd src/<folder>
chmod +x run_single.sh
./run_single.sh
```

If you want to modify KEYWORD_SET_NUM (the size of each document's keyword set), DOCUMENT_NUM, THREAD_NUM and ports, please refer to the relevant file `<system>_sim.rs`.

If you want to test a single NOT query, you need to adjust the comments in the verification section of `baseline_client.rs/baselineh_client.rs/qiyana0_client.rs/qiyana1_client.rs` in 279-291/242-274/234-242 lines.

# Running Client-Master-Workers Interactive Mode
We provide a shell script to support easy execution of the entire system. For example, you can run the following code to test the performance with 4 workers. If you wish to adjust the number of documents, ports, threads, etc., please modify the settings in the `share.rs` file.
```
cd src/<folder>
chmod +x run_distribute.sh
(WORKER_NUM=4, default=8) ./run_distribute.sh
```

When using Qiyana0, you have the option of providing an additional parameter (`MODE=0/1` to represent standard/compressed communication):
```
(WORKER_NUM=2 MODE=1, default=8,1) ./run_distribute.sh
```

Also, if you want to modify KEYWORD_SET_NUM (the size of each document's keyword set), DOCUMENT_NUM, THREAD_NUM and ports, please refer to the relevant file `share.rs`. If you want to test a single NOT query, you need to adjust the comments in the verification section of the relevant file `share.rs`.

# Performance Optimization
The RUSTFLAGS="-C target-cpu=native" flag enables CPU-specific optimizations for maximum performance. This is particularly important for cryptographic operations and large dataset processing.

# Generate graphs
We provided our test data and the Python code for the figures in the evaluation chapter.
```
cd src/graph
python <file_name>.py
```

# Citation
This work has been accepted by IEEE TDSC! To cite Qiyana in academic papers, please use the following entry:
```bibtex
@ARTICLE{11844002,
author={Lin, Yuliang and Wang, Baosheng and Wang, Yi and Chen, Rongmao},
journal={ IEEE Transactions on Dependable and Secure Computing },
title={{ Qiyana: Enabling Boolean Queries for Oblivious Document Ranking and Retrieval }},
year={5555},
volume={},
number={01},
ISSN={1941-0018},
pages={1-18},
url = {https://doi.ieeecomputersociety.org/10.1109/TDSC.2026.3762088},
publisher={IEEE Computer Society},
address={Los Alamitos, CA, USA},
month=dec}
```
