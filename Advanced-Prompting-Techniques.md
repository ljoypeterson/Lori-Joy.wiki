Welcome to the Lori-Joy wiki!

Few-Shot Learning (FSL) (Fei-Fei et al., 2006;
Wang et al., 2019) is often conflated with Few-Shot
Prompting (Brown et al., 2020). It is important
to note that FSL is a broader machine learning
paradigm to adapt parameters with a few examples,
while Few-Shot Prompting is specific to prompts in
the GenAI settings and does not involve updating
model parameters.



2.2.1.1 Few-Shot Prompting Design Decisions
Selecting exemplars for a prompt is a difficult task–
performance depends significantly on various factors of the exemplars (Dong et al., 2023), and only
a limited number of exemplars fit in the typical
LLM’s context window. We highlight six separate
design decisions, including the selection and order of exemplars that critically influence the output
quality (Zhao et al., 2021a; Lu et al., 2021; Ye and
Durrett, 2023) (Figure 2.3).
Exemplar Quantity Increasing the quantity of exemplars in the prompt generally improves model
performance, particularly in larger models (Brown
et al., 2020). However, in some cases, the benefits may diminish beyond 20 exemplars (Liu et al.,
2021).

Translate the word "cheese" to French.
Figure 2.6: ICL from training data prompt. In this
version of ICL, the model is not learning a new skill,
but rather using knowledge likely in its training set.
Exemplar Ordering The order of exemplars affects model behavior (Lu et al., 2021; Kumar and
Talukdar, 2021; Liu et al., 2021; Rubin et al., 2022).
On some tasks, exemplar order can cause accuracy
to vary from sub-50% to 90%+ (Lu et al., 2021).
Exemplar Label Distribution As in traditional
supervised machine learning, the distribution of
exemplar labels in the prompt affects behavior. For
example, if 10 exemplars from one class and 2
exemplars of another class are included, this may
cause the model to be biased toward the first class.
Exemplar Label Quality Despite the general benefit of multiple exemplars, the necessity of strictly
valid demonstrations is unclear. Some work (Min
et al., 2022) suggests that the accuracy of labels is
irrelevant—providing models with exemplars with
incorrect labels may not negatively diminish performance. However, under certain settings, there
is a significant impact on performance (Yoo et al.,


Larger models are often better at handling
incorrect or unrelated labels (Wei et al., 2023c).
It is important to discuss this factor, since if you
are automatically constructing prompts from large
datasets that may contain inaccuracies, it may be
necessary to study how label quality affects your
results.


Exemplar Format The formatting of exemplars
also affects performance. One of the most common
formats is “Q: {input}, A: {label}”, but the optimal
format may vary across tasks; it may be worth
trying multiple formats to see which performs best.
10


There is some evidence to suggest that formats that
occur commonly in the training data will lead to
better performance (Jiang et al., 2020).
Exemplar Similarity Selecting exemplars that
are similar to the test sample is generally beneficial for performance (Liu et al., 2021; Min et al.,
2022). However, in some cases, selecting more
diverse exemplars can improve performance 

(Suet al., 2022; Min et al., 2022).
2.2.1.2 Few-Shot Prompting Techniques
Considering all of these factors, Few-Shot Prompting can be very difficult to implement effectively.
We now examine techniques for Few-Shot Prompting in the supervised setting. Ensembling approaches can also benefit Few-Shot Prompting, but
we discuss them separately (Section 2.2.5).
Assume we have a training dataset, Dtrain
,
which contains multiple inputs Dtrain
xi and outputs
Dtrainyi
, which can be used to few-shot prompt a
GenAI (rather than performing gradient-based updates). Assume that this prompt can be dynamically
generated with respect to Dtest
xi at test time. Here
is the prompt template we will use for this section,
following the ‘input: output‘ format (Figure 2.4):
{Exemplars}
Dtest
xi
:
Figure 2.7: Few-Shot Prompting Template
K-Nearest Neighbor (KNN) (Liu et al., 2021) is
part of a family of algorithms that selects exemplars
similar to Dtest
xi
to boost performance. Although effective, employing KNN during prompt generation
may be time and resource intensive.
Vote-K (Su et al., 2022) is another method to
select similar exemplars to the test sample. In one
stage, a model proposes useful unlabeled candidate
exemplars for an annotator to label. In the second stage, the labeled pool is used for Few-Shot
Prompting. Vote-K also ensures that newly added
exemplars are sufficiently different than existing
ones to increase diversity and representativeness.**


**Self-Generated In-Context Learning (SG-ICL)**
(Kim et al., 2022) leverages a GenAI to automatically generate exemplars. While better than zeroshot scenarios when training data is unavailable,
the generated samples are not as effective as actual
data.

**Prompt Mining **(Jiang et al., 2020) is the process
of discovering optimal "middle words" in prompts
(effectively prompt templates) through large corpus
analysis. For example, instead of using the common "Q: A:" format for few-shot prompts, there
may exist something similar which occurs more frequently in the corpus. Formats which occur more
often in the corpus will likely lead to improved
prompt performance.

More Complicated Techniques such as LENS
(Li and Qiu, 2023a), UDR (Li et al., 2023f), and
Active Example Selection (Zhang et al., 2022a)
leverage iterative filtering, embedding and retrieval,
and reinforcement learning, respectively.



2.2.2 Zero-Shot
In contrast to Few-Shot Prompting, Zero-Shot
Prompting uses zero exemplars. There are a number of well known standalone zero-shot techniques
as well as zero-shot techniques combine with another concept (e.g. Chain of Thought), which we
discuss later (Section 2.2.3).
Role Prompting (Wang et al., 2023j; Zheng
et al., 2023d) , also known as persona prompting
(Schmidt et al., 2023; Wang et al., 2023l), assigns a
specific role to the GenAI in the prompt. For example, the user might prompt it to act like "Madonna"
or a "travel writer". This can create more desirable
outputs for open-ended tasks (Reynolds and McDonell, 2021) and in some cases improve accuracy
on benchmarks (Zheng et al., 2023d).


Style Prompting (Lu et al., 2023a) involves specifying the desired style, tone, or genre in the prompt
to shape the output of a GenAI. A similar effect
can be achieved using role prompting.
Emotion Prompting (Li et al., 2023a) incorporates phrases of psychological relevance to humans
(e.g., "This is important to my career") into the
prompt, which may lead to improved LLM performance on benchmarks and open-ended text generation.
System 2 Attention (S2A) (Weston and
Sukhbaatar, 2023) first asks an LLM to rewrite
the prompt and remove any information unrelated
to the question therein. Then, it passes this new
prompt into an LLM to retrieve a final response.
11
SimToM (Wilf et al., 2023) deals with complicated questions which involve multiple people or
objects. Given the question, it attempts to establish
the set of facts one person knows, then answer the
question based only on those facts. This is a two
prompt process and can help eliminate the effect of
irrelevant information in the prompt.

****## ## Rephrase and Respond (RaR) (Deng et al., 2023)****
instructs the LLM to rephrase and expand the question before generating the final answer. For example, it might add the following phrase to the
question: "Rephrase and expand the question, and
respond". This could all be done in a single pass
or the new question could be passed to the LLM
separately. RaR has demonstrated improvements
on multiple benchmarks.


Re-reading (RE2) (Xu et al., 2023) adds the
phrase "Read the question again:" to the prompt in
addition to repeating the question. Although this is
such a simple technique, it has shown improvement
in reasoning benchmarks, especially with complex
questions.


Self-Ask (Press et al., 2022) prompts LLMs to
first decide if they need to ask follow up questions
for a given prompt. If so, the LLM generates these
questions, then answers them and finally answers
the original question.

2.2.3 Thought Generation
Thought generation encompasses a range of techniques that prompt the LLM to articulate its reasoning while solving a problem (Zhang et al., 2023c).
Chain-of-Thought (CoT) Prompting (Wei et al.,
2022) leverages few-shot prompting to encourage the LLM to express its thought process before
delivering its final answer.5 This technique is occasionally referred to as Chain-of-Thoughts (Tutunov
et al., 2023; Besta et al., 2024; Chen et al., 2023d).
It has been demonstrated to significantly enhance
the LLM’s performance in mathematics and reasoning tasks. In Wei et al. (2022), the prompt includes
an exemplar featuring a question, a reasoning path,
and the correct answer (Figure 2.8).
5We note that such techniques are often described using
words like "think" that anthropomorphize models. We attempt
not to use this language, but do use original authors’ language
where appropriate.
Q: Jack has two baskets, each containing
three balls. How many balls does Jack have
in total?
A: One basket contains 3 balls, so two baskets contain 3 * 2 = 6 balls.
Q: {QUESTION}
A:

Figure 2.8: A One-Shot Chain-of-Thought Prompt.

2.2.3.1 Zero-Shot-CoT
The most straightforward version of CoT contains
zero exemplars. It involves appending a thought
inducing phrase like "Let’s think step by step." (Kojima et al., 2022) to the prompt. Other suggested
thought-generating phrases include "Let’s work
this out in a step by step way to be sure we have the
right answer" (Zhou et al., 2022b) and "First, let’s
think about this logically" (Kojima et al., 2022).
Yang et al. (2023a) searches for an optimal thought
inducer. Zero-Shot-CoT approaches are attractive
as they don’t require exemplars and are generally
task agnostic.

Step-Back Prompting (Zheng et al., 2023c) 
is a modification of CoT where the LLM is first asked
a generic, high-level question about relevant concepts or facts before delving into reasoning. This
approach has improved performance significantly
on multiple reasoning benchmarks for both PaLM2L and GPT-4.

Analogical Prompting (Yasunaga et al., 2023)
is similar to SG-ICL, and automatically generates
exemplars that include CoTs. It has demonstrated
improvements in mathematical reasoning and code
generation tasks.

Thread-of-Thought (ThoT) Prompting (Zhou
et al., 2023) consists of an improved thought inducer for CoT reasoning. Instead of "Let’s think
step by step," it uses "Walk me through this context
in manageable parts step by step, summarizing and
analyzing as we go." This thought inducer works
well in question-answering and retrieval settings,
especially when dealing with large, complex contexts.
Tabular Chain-of-Thought (Tab-CoT) (Jin and
Lu, 2023) consists of a Zero-Shot CoT prompt that
makes the LLM output reasoning as a markdown
12
table. This tabular design enables the LLM to improve the structure and thus the reasoning of its
output.

2.2.3.2 Few-Shot CoT
This set of techniques present the LLM with multiple exemplars, which include chains-of-thought.
This can significantly enhance performance. This
technique is occasionally referred to as ManualCoT (Zhang et al., 2022b) or Golden CoT (Del and
Fishel, 2023).

Contrastive CoT Prompting (Chia et al., 2023)
adds both exemplars with incorrect and correct explanations to the CoT prompt in order to show the
LLM how not to reason. This method has shown
significant improvement in areas like Arithmetic
Reasoning and Factual QA.

Uncertainty-Routed CoT Prompting (Google,
2023) samples multiple CoT reasoning paths, then
selects the majority if it is above a certain threshold (calculated based on validation data). If not, it
samples greedily and selects that response. This
method demonstrates improvement on the MMLU
benchmark for both GPT4 and Gemini Ultra models.

**Complexity-based Prompting** (Fu et al., 2023b)
involves two major modifications to CoT. First, it
selects complex examples for annotation and inclusion in the prompt, based on factors like question length or reasoning steps required. Second,
during inference, it samples multiple reasoning
chains (answers) and uses a majority vote among
chains exceeding a certain length threshold, under
the premise that longer reasoning indicates higher
answer quality. This technique has shown improvements on three mathematical reasoning datasets.

Active Prompting (Diao et al., 2023) starts with
some training questions/exemplars, asks the LLM
to solve them, then calculates uncertainty (disagreement in this case) and asks human annotators to
rewrite the exemplars with highest uncertainty.

Memory-of-Thought Prompting (Li and Qiu,
2023b) leverage unlabeled training exemplars to
build Few-Shot CoT prompts at test time. Before
test time, it performs inference on the unlabeled
training exemplars with CoT. At test time, it retrieves similar instances to the test sample. This
technique has shown substantial improvements in
benchmarks like Arithmetic, commonsense, and
factual reasoning.

Automatic Chain-of-Thought (Auto-CoT) Prompting (Zhang et al., 2022b) uses Wei et al. (2022)’s
Zero-Shot prompt to automatically generate chains
of thought. These are then used to build a Few-Shot
CoT prompt for a test sample.

2.2.4 Decomposition
Significant research has focused on decomposing
complex problems into simpler sub-questions. This
is an effective problem-solving strategy for humans
as well as GenAI (Patel et al., 2022). Some decomposition techniques are similar to thought-inducing
techniques, such as CoT, which often naturally
breaks down problems into simpler components.
However, explicitly breaking down problems can
further improve LLMs’ problem solving ability.

Least-to-Most Prompting (Zhou et al., 2022a)
starts by prompting a LLM to break a given problem into sub-problems without solving them. Then,
it solves them sequentially, appending model responses to the prompt each time, until it arrives
at a final result. This method has shown significant improvements in tasks involving symbolic
manipulation, compositional generalization, and
mathematical reasoning.

Decomposed Prompting (DECOMP) (Khot
et al., 2022) Few-Shot prompts a LLM to show it
how to use certain functions. These might include
things like string splitting or internet searching;
these are often implemented as separate LLM calls.
Given this, the LLM breaks down its original problem into sub-problems which it sends to different
functions. It has shown improved performance over
Least-to-Most prompting on some tasks.

Plan-and-Solve Prompting (Wang et al., 2023f)
consists of an improved Zero-Shot CoT prompt,
"Let’s first understand the problem and devise a
plan to solve it. Then, let’s carry out the plan and
solve the problem step by step". This method generates more robust reasoning processes than standard
Zero-Shot-CoT on multiple reasoning datasets.
Tree-of-Thought (ToT) (Yao et al., 2023b), also
known as Tree of Thoughts, (Long, 2023), creates a
tree-like search problem by starting with an initial
problem then generating multiple possible steps in
the form of thoughts (as from a CoT). It evaluates
the progress each step makes towards solving the
13
problem (through prompting) and decides which
steps to continue with, then keeps creating more
thoughts. ToT is particularly effective for tasks that
require search and planning.

Recursion-of-Thought (Lee and Kim, 2023) is
similar to regular CoT. However, every time it encounters a complicated problem in the middle of its
reasoning chain, it sends this problem into another
prompt/LLM call. After this is completed, the answer is inserted into the original prompt. In this
way, it can recursively solve complex problems, including ones which might otherwise run over that
maximum context length. This method has shown
improvements on arithmetic and algorithmic tasks.
Though implemented using fine-tuning to output a
special token that sends sub-problem into another
prompt, it could also be done only through prompting.

Program-of-Thoughts (Chen et al., 2023d) uses
LLMs like Codex to generate programming code
as reasoning steps. A code interpreter executes
these steps to obtain the final answer. It excels in
mathematical and programming-related tasks but
is less effective for semantic reasoning tasks.
Faithful Chain-of-Thought (Lyu et al., 2023)
generates a CoT that has both natural language and
symbolic language (e.g. Python) reasoning, just
like Program-of-Thoughts. However, it also makes
use of different types of symbolic languages in a
task-dependent fashion.

Skeleton-of-Thought (Ning et al., 2023) focuses
on accelerating answer speed through parallelization. Given a problem, it prompts an LLM to create
a skeleton of the answer, in a sense, sub-problems
to be solved. Then, in parallel, it sends these questions to an LLM and concatenates all the outputs
to get a final response.

2.2.5 Ensembling
In GenAI, ensembling is the process of using multiple prompts to solve the same problem, then aggregating these responses into a final output. In many
cases, a majority vote—selecting the most frequent
response—is used to generate the final output. Ensembling techniques reduce the variance of LLM
outputs and often improving accuracy, but come
with the cost of increasing the number of model
calls needed to reach a final answer.

Demonstration Ensembling (DENSE) (Khalifa
et al., 2023) creates multiple few-shot prompts,
each containing a distinct subset of exemplars from
the training set. Next, it aggregates over their outputs to generate a final response.
Mixture of Reasoning Experts (MoRE) (Si et al.,
2023d) creates a set of diverse reasoning experts
by using different specialized prompts for different
reasoning types (such as retrieval augmentation
prompts for factual reasoning, Chain-of-Thought
reasoning for multi-hop and math reasoning, and
generated knowledge prompting for commonsense
reasoning). The best answer from all experts is
selected based on an agreement score.
Max Mutual Information Method (Sorensen
et al., 2022) creates multiple prompt templates with
varied styles and exemplars, then selects the optimal template as the one that maximizes mutual
information between the prompt and the LLM’s
outputs.

Self-Consistency (Wang et al., 2022) is based
on the intuition that multiple different reasoning
paths can lead to the same answer. This method
first prompts the LLM multiple times to perform
CoT, crucially with a non-zero temperature to elicit
diverse reasoning paths. Next, it uses a majority
vote over all generated responses to select a final
response. Self-Consistency has shown improvements on arithmetic, commonsense, and symbolic
reasoning tasks.

Universal Self-Consistency (Chen et al., 2023e)
is similar to Self-Consistency except that rather
that selecting the majority response by programmatically counting how often it occurs, it inserts
all outputs into a prompt template that selects the
majority answer. This is helpful for free-form text
generation and cases where the same answer may
be output slightly differently by different prompts.
Meta-Reasoning over Multiple CoTs (Yoran
et al., 2023) is similar to universal SelfConsistency; it first generates multiple reasoning
chains (but not necessarily final answers) for a
given problem. Next, it inserts all of these chains
in a single prompt template then generates a final
answer from them.

DiVeRSe (Li et al., 2023i) creates multiple
prompts for a given problem then performs SelfConsistency for each, generating multiple reason14
ing paths. They score reasoning paths based on
each step in them then select a final response.
Consistency-based Self-adaptive Prompting
(COSP) (Wan et al., 2023a) constructs Few-Shot
CoT prompts by running Zero-Shot CoT with
Self-Consistency on a set of examples then
selecting a high agreement subset of the outputs
to be included in the final prompt as exemplars. It
again performs Self-Consistency with this final
prompt.

Universal Self-Adaptive Prompting (USP) (Wan
et al., 2023b) builds upon the success of COSP, aiming to make it generalizable to all tasks. USP makes
use of unlabeled data to generate exemplars and a
more complicated scoring function to select them.
Additionally, USP does not use Self-Consistency.
Prompt Paraphrasing (Jiang et al., 2020) transforms an original prompt by changing some of the
wording, while still maintaining the overall meaning. It is effectively a data augmentation technique
that can be used to generate prompts for an ensemble.


2.2.6 Self-Criticism
When creating GenAI systems, it can be useful to
have LLMs criticize their own outputs (Huang et al.,
2022). This could simply be a judgement (e.g., is
this output correct) or the LLM could be prompted
to provide feedback, which is then used to improve
the answer. Many approaches to generating and
integrating self-criticism have been developed.

Self-Calibration (Kadavath et al., 2022) first
prompts an LLM to answer a question. Then, it
builds a new prompt that includes the question, the
LLM’s answer, and an additional instruction asking
whether the answer is correct. This can be useful
for gauging confidence levels when applying LLMs
when deciding when to accept or revise the original
answer.

Self-Refine (Madaan et al., 2023) is an iterative
framework where, given an initial answer from the
LLM, it prompts the same LLM to provide feedback on the answer, and then prompts the LLM to
improve the answer based on the feedback. This
iterative process continues until a stopping condition is met (e.g., max number of steps reached).
Self-Refine has demonstrated improvement across
a range of reasoning, coding, and generation tasks.

Reversing Chain-of-Thought (RCoT) (Xue
et al., 2023) first prompts LLMs to reconstruct
the problem based on generated answer. Then, it
generates fine-grained comparisons between the
original problem and the reconstructed problem
as a way to check for any inconsistencies. These
inconsistencies are then converted to feedback for
the LLM to revise the generated answer.

Self-Verification (Weng et al., 2022) generates multiple candidate solutions with Chain-ofThought (CoT). It then scores each solution by
masking certain parts of the original question and
asking an LLM to predict them based on the rest
of the question and the generated solution. This
method has shown improvement on eight reasoning
datasets.

Chain-of-Verification (COVE) (Dhuliawala
et al., 2023) first uses an LLM to generate an
answer to a given question. Then creates a list
of related questions that would help verify the
correctness of the answer. Each question is
answered by the LLM, then all the information
is given to the LLM to produce the final revised
answer. This method has shown improvements in
various question-answering and text-generation
tasks.

Cumulative Reasoning (Zhang et al., 2023b)
first generates several potential steps in answering
the question. It then has a LLM evaluate them, deciding to either accept or reject these steps. Finally,
it checks whether it has arrived at the final answer.
If so, it terminates the process, but otherwise it
repeats it. This method has demonstrated improvements in logical inference tasks and mathematical
problem.

2.3 Prompting Technique