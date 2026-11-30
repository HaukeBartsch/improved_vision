# What is new in AI this morning?

I am doing a text detection network specifically for medical images. They arrised as secondary captures but they are also generated from orientation markers in modalities like MG.

The workflow is always the same, add images from a new or underrepresented modality to the test data, add text and use those in a model training run together with historic data. Start fine-tuning from a base model and check if the number of false negatives is better than in the previous model. If the number of false negatives in better check for false positives. Update to a better base model when this makes the overall model better.

Need for manual check: There is a potential error case. If we add new images we have to assume that they do not yet contain text. That is sometimes not true. In these cases the model might learn to not detect text on these modalities, or learn to not detect that type of text on all images. This means that the algorithm we have needs a review process - to add markers to existing text on new images before they can be added to the training data.

During the agentic workflow (model thinking) contains sections like: "I assume that these regions contain previous text... Let me check if those regions contain text... Lines of text seem to overlap with each other...". In all of these cases the LLM has seen issues usually detected in a manual check. It is using its Vision portion to improve training data.

So why are we training these text detection networks if for difficult cases the LLM can find text better?
