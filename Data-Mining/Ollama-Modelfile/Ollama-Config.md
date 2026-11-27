# How config _ollama_ models?

---

## Instructions

| Instruction  | Application                         |
| :----------: | :---------------------------------- |
|    `FROM`    | Set Base Model                      |
| `PARAMETER`  | Set Generation & Run Parameters     |
|  `TEMPLATE`  | Prompt Structure                    |
|   `SYSTEM`   | System Prompt Defintion             |
|  `LICENSE`   | Publishing License for Model        |
|  `MESSAGE`   | Set Chat History                    |
| `CAPABILITY` | Define Additional Feature of Model  |
|  `REQUIRES`  | Ollama Minimum Version to Run Model |

### PARAMETER Parameters

```dockerfile
PARAMETER <parameter_name> <value>
```

#### Sampling Parameters

> These parameters determine how the model selects the next token.

|   Parameter   | Type  | Default Value | Description                                                                                  |
| :-----------: | :---: | :-----------: | :------------------------------------------------------------------------------------------- |
| `temperature` | float |      0.8      | Degree of randomness and response diversity                                                  |
|    `top_k`    |  int  |      40       | Restricting the selection to the K most likely tokens                                        |
|    `top_p`    | float |      0.9      | Selecting tokens based on cumulative probability                                             |
|    `min_p`    | float |      0.0      | Removing tokens whose probability, relative to the most probable token, is below a threshold |
|    `tfs_z`    | float |      1.0      | Tail-Free Sampling Configuration                                                             |
|  `typical_p`  | float |      1.0      | Typical Sampling Configuration                                                               |

---

**`temperature, min_p, top_p, top_k`**

When generating text, a language model attempts to select the next token from the set of possible tokens at each step. The "temperature" parameter influences the probability distribution used for selecting these tokens.

##### 1. How the model selects the next token?

Suppose we ask the model: **_"What is the capital of Iran?"_**

After processing the input, the model concludes that the potential next tokens could include the following:

| Prior probability | Potential token |
| :---------------: | :-------------: |
|      Tehran       |       80%       |
|      Mashhad      |       10%       |
|      Esfahan      |       5%        |
|      Shiraz       |       3%        |
|   Other Tokens    |       2%        |

- We call this a probability distribution.

> The model does not necessarily always select the token with the highest probability; instead, it can choose from among the possible tokens using a sampling method.

##### 2. What's Temperature?

> Temperature controls the degree of concentration or dispersion of the token probability distribution.

In simple term:

- **Low temperature:** Probability becomes more concentrated on the most likely tokens.
- **High temperature:** The probability of other tokens increases, and the distribution becomes more spread out.

##### 3. Mathematical Analysis of Temperature

Before converting the output into probabilities, the model generates a numerical value for each token, which we call a "logit."

We use the Softmax function to convert logits into probabilities.

![Softmax](assets/softmax.png)

However, when Temperature enters the calculations, the formula changes as follows:

![Softmax with Logit](assets/logit-softmax.png)

| Symbol  | Description                               |
| :-----: | :---------------------------------------- |
| \(P_i\) | Token selection probability               |
| \(z_i\) | Logit Token Value                         |
|  \(T\)  | Temperature value                         |
|  \(e\)  | Napier's constant (approximately 2.71828) |
|  \(n\)  | Number of potential tokens                |

So, Temperature essentially controls the sensitivity of the probability distribution to the differences between the logits.

```python
import numpy as np

logits = np.array([4, 2, 1, 0])

def softmax_temperature(logits, temperature):
    scaled = logits / temperature

    exp_values = np.exp(scaled - np.max(scaled))

    probabilities = exp_values / exp_values.sum()

    return probabilities

for t in [0.1, 0.5, 0.7, 1.0, 1.5, 2.0]:
    probabilities = softmax_temperature(logits, t)

    print(f"Temperature = {t}")

    for p in probabilities:
        print(f"{p * 100:.2f}%")

    print("-" * 30)
```

##### 4. Choosing the Right Temperature in Ollama

| Application                    | Suggested Temperature |
| :----------------------------- | :-------------------: |
| (Data Extraction)              |       0.0 - 0.2       |
| Data Analysis                  |       0.1 - 0.4       |
| Programming                    |       0.1 - 0.5       |
| Answering Scientific Questions |       0.2 - 0.5       |
| General Conversation           |       0.6 - 0.8       |
| Creative Content Creation      |       0.8 - 1.2       |
| Ideation                       |       0.9 - 1.5       |

> These figures represent suggested ranges for testing, not definitive standards. The recommendations provided by the manufacturer of each specific model are also important.

#### 5. What's Top-K?
> `top_k` limits the number of tokens allowed to enter the sampling stage. In other words, only the K tokens with the highest probabilities are retained, while the remaining tokens are discarded.

The remaining probabilities are re-normalized, since the sum of the remaining probabilities equals n percent.

`P(x) = top-k remains / Zigma(top-k remains)`

#### 6. what's Top-P (Nucleus Sampling)?
Instead of limiting the number of tokens, `top_p` selects them based on the cumulative sum of their probabilities.

This method is also known as Nucleus Sampling.
It sorts the token models from highest to lowest probability and sums the probabilities.

| Token | Probability | Cumulative probability |
| :---: | :---------: | :--------------------: |
|   A   |     40%     |          40%           |
|   B   |     25%     |          65%           |
|   C   |     15%     |          80%           |
|   D   |     10%     |          90%           |
|   E   |     7%      |          97%           |
|   F   |     3%      |          100%          |

Now, if we set `top_p` to 0.90:

A + B + C + D = 90%

Therefore, four tokens remain.

#### 7. What's Min-P?

`min_p` sets a relative threshold for token probabilities.

In other words, it compares the probability of each token against the probability of the most likely token.
Any token with a probability below this threshold is removed.

![P-Min](assets/min-p.png)

#### 8. What's Typical-P?

To understand `typical_p`, we must first become familiar with a statistical concept:

Surprisal

In information theory, the surprisal associated with observing an event is inversely related to its probability:

![Typical P](assets/typical-p.png)

In other words:
- An event with a high probability involves little surprise.
- An event with a low probability involves a great deal of surprise.

> Typical Sampling does not always select the token with the highest probability. Its goal is to choose tokens whose degree of surprise is closer to the amount expected by the model.

Another important concept is entropy. Entropy measures the degree of uncertainty in a probability distribution.

![Entropy](assets/entropy.png)

In Typical Sampling, the level of surprise associated with each token is compared against the entropy of the distribution:

![Surprisal](assets/surprisal.png)

The lower the value of `D(x_i)`, the closer the token—in terms of information—is to the distribution's typical behavior.

>In `top_p`, tokens are sorted based on probability.
However, in `typical_p`, the sorting criterion is the informational distance from entropy.

#### 9. What's TFS_Z (Tail-Free Sampling)?

To understand this algorithm, we must realize that the probability distribution of tokens typically has an imbalanced shape.

| Token | Probability |
| :---: | :---------: |
|   A   |     45%     |
|   B   |     25%     |
|   C   |     15%     |
|   D   |     8%      |
|   E   |     4%      |
|   F   |     2%      |
|   G   |     1%      |

In this distribution, the first few tokens account for the bulk of the probability, while the tokens at the end have a very low probability.

Tail-Free Sampling attempts to identify and limit the end portion of the distribution—the "tail"—by analyzing variations within the probability distribution.

- First, the probabilities of the tokens are sorted in descending order:

![Desc Sort](assets/desc-sort.png)

Next, the successive changes in this distribution are examined.

The core idea is that points where the behavior of the probability distribution shifts noticeably may indicate the onset of the distribution's "tail."

In the original Tail-Free Sampling (TFS) method, discrete derivatives of the probability distribution are used to analyze these changes.

Thus, unlike `top_k`—which retains a fixed number of tokens—and `top_p`—which uses the cumulative probability as a criterion—TFS focuses on the shape of the probability distribution itself.

#### 10. Sampling vs Greedy Decoding
> How does the model select the final token from among the possible tokens?

- **Greedy Decoding**

At each stage, the token that has the highest probability is selected:

![0](assets/0.png)

This means that the most probable token is always selected.

- **Sampling**

In this method, selection is based on a probability distribution; therefore, a token with a probability lower than the highest probability may be chosen.

> Note: "Sampling" does not imply a purely random selection; rather, it is a weighted random selection based on a probability distribution.

---

#### Repetition Parameters

> These parameters are for controlling repetition in the model's response.
> These parameters aim to prevent the excessive repetition of tokens and text patterns.

|      Parameter      | Type  | Default Value | Description                                                      |
| :-----------------: | :---: | :-----------: | :--------------------------------------------------------------- |
|   `repeat_last_n`   |  int  |      64       | The number of previous tokens considered for checking repetition |
|  `repeat_penalty`   | float |      1.0      | Severity of the penalty for token repetition                     |
| `presence_penalty`  | float |      0.0      | Penalty for reusing tokens that have already appeared            |
| `frequency_penalty` | float |      0.0      | Penalty proportional to the number of token repetitions          |

#### 1. What's Repeat Last-N?

This parameter determines how many previous tokens the model should consider when checking for repetition.

In other words, it defines a scope for checking repetitions.

> -1 value is for Using the Context Window Size

#### 2. What's Repeat Penalty?

This parameter determines the severity of the penalty for repetition. In other words, when selecting a token, the model applies a heavier penalty to tokens that fall within the repetition check range.

The model generates a value called a "logit" for each token.

Before being converted into probabilities, these logits are influenced by various parameters.

In a common implementation—such as the "repetition penalty" algorithm found in the `llama.cpp` family—the logit for a token is modified if that token has already been used.

![Repeatation Penalty](assets/repeatation-penalty.png)

- \(z\): Initial logit
- \(z'\): Modified logit
- \(r\): Repeat penalty value

The goal is to reduce the probability of a token being re-selected.

> Note: This formula pertains to a specific implementation method; exact details may vary depending on the backend and version.

#### 3. What's Presence Penalty?

This parameter reduces the likelihood of reusing tokens that have already appeared at least once in the text.

An important point is that the frequency of repetition does not matter; only the prior presence of the token is significant.

- For example:
```Python is a programming language.```

The model is evaluating potential tokens to continue the text.

If `presence_penalty` is enabled, tokens that have already appeared are subject to a penalty.

Let’s assume that in the previous text, token A appeared once and token B appeared five times. With Presence Penalty, both tokens receive the same penalty, because both have appeared previously.

**A simple illustration of this concept:**

![Presence Penalty](assets/presence-penalty.png)

- \(z_i\): Initial logit of the token
- (λ_p): Value of `presence_penalty`
- \(c_i\): Number of times the token has appeared
- (**1**): Indicator function

**The indicator function operates as follows:**

![Indiactor](assets/indiactor.png)

Therefore, if the token has already appeared, it receives a penalty.

#### 4. What's Frequency Penalty?

This parameter also prevents token repetition; however, unlike the Presence Penalty, the severity of the penalty depends on the number of times a token has been repeated.

The more frequently a token has been repeated, the greater the penalty it incurs.

![Frequency Penalty](assets/frequency-penalty.png)

- \(z_i\): Initial logit
- \(λ_f): Frequency penalty value
- \(c_i\): Token repetition count

In this case, the penalty is directly proportional to the number of repetitions.

#### 5. Presence vs Frequency Penalty

These two parameters are very similar, but they have one fundamental difference.

Suppose token A appears once and token B appears five times in the text.

If we set the penalty value to 0.5:

![1](assets/1.png)

#### Mirostat Parameters

> Mirostat is a method for controlling perplexity and maintaining a balance between diversity and coherence in generated text.

|   Parameter    | Type  | Default Value | Description                                |
| :------------: | :---: | :-----------: | :----------------------------------------- |
| `mirostat_tau` | float |      5.0      | Target Perplexity Value                    |
| `mirostat_eta` | float |      0.1      | Learning rate and algorithm response speed |
|   `mirostat`   |  int  |       0       | Activating Mirostat                        |

- (0: disabled, 1: mirostat v1, 2: mirostat v2)

> **Note:** When Mirostat is enabled, sampling settings may have a different effect.

#### Context & Generation Parameters

> Controlling Context Capacity and Generating Output

|      Parameter      |  Type  |  Default Value   | Description                                    |
| :-----------------: | :----: | :--------------: | :--------------------------------------------- |
|      `num_ctx`      |  int   |       2048       | Context Window Size                            |
|    `num_predict`    |  int   |        -1        | Maximum number of output tokens                |
| `draft_num_predict` |  int   | Method-dependent | Number of Draft Tokens in Speculative Decoding |
|       `seed`        |  int   |        0         | Setting the Seed for Generation                |
|       `stop`        | string | Model-depemdent  | Defining the production stoppage term          |

- `num_ctx`: Determines the model's conversational memory in terms of the number of tokens.
- `num_predict`: Specifies the length limit for the response.
- `seed`: Used for relative reproducibility of the output.

> It does not guarantee that the output will be exactly the same across all hardware and operating conditions.

- `stop`: Can be defined multiple times.

#### Runtime Parameters

|  Parameter   | Application                                  |
| :----------: | :------------------------------------------- |
|  `num_gpu`   | Number of layers transferred to the GPU      |
| `num_thread` | Number of CPU threads                        |
| `num_batch`  | Processing Batch Size                        |
|  `use_mmap`  | Using Memory Mapping                         |
| `use_mlock`  | Locking the model memory                     |
|    `numa`    | Using NUMA                                   |
|    `numa`    | Settings related to NUMA memory architecture |

---

### TEMPLATE Settings

> A `TEMPLATE` is used to define the structure of the input sent to the model.

> Ollama uses Go Template Syntax for its templates.

| Variable          | Description                |
| :---------------- | :------------------------- |
| `{{ .System }}`   | System Prompt              |
| `{{ .Response }}` | Place to Generate Response |
| `{{ .Prompt }}`   | User Prompt                |

> The exact format depends on the architecture and the model's conversation format.

### SYSTEM Settings

> It is used to determine the overall behavior of the model.

**Controllable aspects:**

- Model role
- Tone of response
- Language of response
- Behavioral constraints
- Domain of expertise
- Response structure
- Level of detail

> **Note:** A system prompt does not, by itself, add new capabilities to the model; it merely guides its expected behavior.

### MESSAGE Settings

> It is used to define sample conversations.

**Sample:**

```dockerfile
MESSAGE <role> <content>
```

|    Role     | Target                |
| :---------: | :-------------------- |
|   `user`    | User Sample Message   |
|  `system`   | System Message        |
| `assistant` | Model Sample Response |

```dockerfile
MESSAGE user Hello.
MESSAGE assistant Hi. How can I help you?
```

> This feature is used to define sample conversational behaviors for the model.

### FROM Settings

> The base model that we want to customize.

**Use an existing model:**

```dockerfile
FROM llama3.2
```

**Using `GGUF` file:**

```dockerfile
FROM ./model.gguf
```

**Using `safetensor` model:**

```dockerfile
FROM ./model-directory
```

### ADAPTER Settings

> This command is used for utilizing models that have been fine-tuned via methods such as LoRA and QLoRA.

```dockerfile
FROM llama3.2

ADAPTER ./my-lora-adapter
```

### LICENSE Settings

> This instruction is for specifying the legal terms for the release of the model.

```dockerfile
LICENSE """
MIT License
...
"""
```

### CAPABILITY Settings

> Regarding the announcement of an additional capability for the model: this feature is introduced in the current documentation for GGUF and MLX models.

```dockerfile
CAPABILITY decision
```

- The `decision` capability should be used for models that have been trained with decision-making prompts associated with System One.
-

### REQUIRES Settings

> To specify the minimum required version of Ollama. If the Ollama version is lower than the required version, the model will not be compatible with that version.

```dockerfile
REQUIRES 0.14.0
```

---