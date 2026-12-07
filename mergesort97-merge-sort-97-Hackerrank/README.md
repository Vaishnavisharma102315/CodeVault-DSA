# [Merge Sort 97](https://www.hackerrank.com/contests/lpu-ca3-k3p24sw/challenges/merge-sort-97/problem?isFullScreen=true)
## Medium
<div class="challenge-body-html"><div class="challenge_problem_statement"><div class="msB challenge_problem_statement_body"><div class="hackdown-content"><svg style="display: none;"><defs id="MathJax_SVG_glyphs"></defs></svg><h1>Merge Sort</h1>

<p>You are given an array of N integers. Your task is to sort the array in ascending order using the Merge Sort algorithm.</p>

<p>Merge Sort is a Divide and Conquer algorithm that divides the array into smaller subarrays, recursively sorts them, and then merges the sorted subarrays to produce the final sorted array.</p>

<p><strong>Your task is to:</strong></p>

<ol>
<li>Divide the array into two halves.</li>
<li>Recursively sort both halves.</li>
<li>Merge the sorted halves into a single sorted array.</li>
</ol>

<p>Print the final sorted array in ascending order.</p>

<p><strong>Note:</strong> You must implement the Merge Sort algorithm. Using built-in sorting functions such as sort() is not allowed.</p></div></div></div><div class="challenge_input_format"><div class="msB challenge_input_format_title"><p><strong>Input Format</strong></p></div><div class="msB challenge_input_format_body"><div class="hackdown-content"><svg style="display: none;"><defs id="MathJax_SVG_glyphs"></defs></svg><p>The first line contains an integer N, representing the number of elements in the array.</p>

<p>The second line contains N space-separated integers representing the array elements.</p></div></div></div><div class="challenge_constraints"><div class="msB challenge_constraints_title"><p><strong>Constraints</strong></p></div><div class="msB challenge_constraints_body"><div class="hackdown-content"><svg style="display: none;"><defs id="MathJax_SVG_glyphs"></defs></svg><p>1 ≤ N ≤ 100000</p>

<p>-10^9 ≤ A[i] ≤ 10^9</p></div></div></div><div class="challenge_output_format"><div class="msB challenge_output_format_title"><p><strong>Output Format</strong></p></div><div class="msB challenge_output_format_body"><div class="hackdown-content"><svg style="display: none;"><defs id="MathJax_SVG_glyphs"></defs></svg><p>Print N space-separated integers representing the sorted array in ascending order.</p></div></div></div><div class="challenge_sample_input"><div class="msB challenge_sample_input_title"><p><strong>Sample Input 0</strong></p></div><div class="msB challenge_sample_input_body"><div class="hackdown-content"><svg style="display: none;"><defs id="MathJax_SVG_glyphs"></defs></svg><div class="highlight"><pre><span></span><span class="err">6</span>
<span class="err">38 27 43 3 9 82</span>
</pre></div>
</div></div></div><div class="challenge_sample_output"><div class="msB challenge_sample_output_title"><p><strong>Sample Output 0</strong></p></div><div class="msB challenge_sample_output_body"><div class="hackdown-content"><svg style="display: none;"><defs id="MathJax_SVG_glyphs"></defs></svg><div class="highlight"><pre><span></span><span class="err">3 9 27 38 43 82</span>
</pre></div>
</div></div></div><div class="challenge_explanation"><div class="msB challenge_explanation_title"><p><strong>Explanation 0</strong></p></div><div class="msB challenge_explanation_body"><div class="hackdown-content"><svg style="display: none;"><defs id="MathJax_SVG_glyphs"></defs></svg><p>The given array is [38, 27, 43, 3, 9, 82].</p>

<p>Merge Sort divides the array into smaller subarrays, sorts each subarray recursively, and merges them in ascending order.</p>

<p>After merging all the sorted subarrays, the final sorted array becomes [3, 9, 27, 38, 43, 82].</p></div></div></div></div>