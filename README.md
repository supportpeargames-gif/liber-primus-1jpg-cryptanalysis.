# liber-primus-1jpg-cryptanalysis.
Negative results &amp; statistical cryptanalysis of Cicada 3301 Liber Primus Page 1.jpg (~147.5M combinations tested via Python/Numba &amp; GPT-6.3 Astra, including permutation p-values and doublet suppression analysis).

Cryptanalysis of Liber Primus Page 1.jpg (Negative Results)

Target: Liber Primus (Part 2), Page 1.jpg (266 runes, 57 hyphens, 5 dots, 13 ᚠ runes).
Tools & Workflow: Assisted by GPT-6.3 Astra for hypothesis design, MIDI extraction, and custom Python/Numba script generation (lp29.py), validated against 50–100 randomized rune permutations per hypothesis to filter out statistical noise.

How to Reproduce (lp29.py)

bash
pip install numpy==2.3.5 numba==0.63.1
python lp29.py --seed 3301 --workers 6 --out results
Full logs and raw outputs are archived in LP29_results.zip.

Summary of Ruled-Out Hypotheses (~147.5M total checks)


1. Classical Polyalphabetic & Number-Theoretic Shifts (~6.1M checks)

• Autokey ciphers (plaintext and ciphertext feedback, key lengths 1–8) with and without ᚠ skipping, including key resets after word/sentence delimiters (- and .).
• Mathematical sequences: Shifts using primes (\(p_{n}\)), Euler's totient (\(\varphi(p_n)\)), and Fibonacci sequences.
• Running key ciphers (mod 29, reversed alphabet, and prime values \(q(x) \bmod 29\)) tested against William Blake (The Marriage of Heaven and Hell), Ralph Waldo Emerson (Self-Reliance), Aleister Crowley (Liber AL vel Legis), and the solved sections of Liber Primus.

2. Cross-Modal & External Data Keys (141,322,020 checks via lp29.py)


Direction	Checks on Text	Min \(\chi ^{2}\)	Permutations \(\le \) Min	\(p\)-value
Music & Constants
	68,476	29,456.66	50 / 50	1.0000
GPS Coordinates
	12,064	29,547.81	29 / 50	0.5882
Hill \(2 \times 2 \pmod{29}\)
	2,046,240	25,640.58	40 / 50	0.8039
Word-Length Shifts
	644,240	26,350.66	30 / 50	0.6078
Global Minimum
	2,771,020	25,640.58	43 / 50	0.8627

• Music & Constants: Extracted MIDI note sequences, intervals, attack timings, and pitch classes from The Instar Emergence and Interconnectedness, plus constants (3301, 1033, 761, 509, 89, 137, 1595277641) and magic squares (3301 5×5, 1033 7×7 and 5×5).
• GPS Coordinates: Tested all 22 physical poster coordinates from 2012 and 2013 (decimal degrees, DMS, digit sums, fractional parts).
• Linear Bigram Ciphers: Exhaustive search across all \(682,080\) invertible matrices in \(GL(2, 29)\) for continuous runes, 1-rune offset, and word-bounded pairs.
• Word-Length Correlations: Tested word-length vector (\(L\), 63 words) against MIDI/GPS sequences and as dynamic key offsets.

Key Statistical Observation (Doublet Suppression)

While the Index of Coincidence is nearly uniform (\(IC = 0.034558\) vs. \(0.034483\) random), the fragment contains only 1 adjacent rune doublet (ᛠᛠ at rune indices 194–195, frequency \(0.3774\%\)), compared to an expected \(9.16\) doublets.
• Using exact combinatorial calculation preserving the frequencies of all 29 runes, the probability of observing \(\le 1\) doublet by chance is \(0.0915\%\) (~1 in 1,093).
• This strongly reinforces that the underlying cipher mechanism explicitly suppresses adjacent identical ciphertext runes (\(C_i \neq C_{i-1}\)) via state-dependent feedback or non-linear rotor/stream stepping rather than independent keystream addition or linear \(2 \times 2\) matrix transformations.
