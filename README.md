<h1>Crowdsourcing Competitions: NLP Analysis of Participation Drivers</h1>

<h2>Description</h2>
This project analysed how the linguistic and structural features of Kaggle competition descriptions influence solver participation. By combining NLP feature engineering, statistical modelling, and machine learning, the study identified which writing styles, tones, and structures most effectively drive solver engagement. The findings provide actionable recommendations for competition organisers and platform operators to optimise engagement in future challenges.  
<br />

<h2>Languages and Utilities Used</h2>

- <b>Python</b>  
- <b>Natural Language Processing (NLP)</b>  
- <b>spaCy, BERT, GPT-2</b>  
- <b>Hugging Face Transformers</b>  
- <b>SHAP (explainability)</b>  
- <b>Scikit-learn, XGBoost, Random Forest</b>  
- <b>HDBSCAN & UMAP (clustering & dimensionality reduction)</b>  


<h2>Methodology</h2>

1. <b>Data Preparation & Filtering</b>  
   - Source: Kaggle competition dataset (2010–2025).  
   - Excluded competitions during the pandemic (2020–2021) and those longer than 30 days to avoid bias.  
   - Focused on competitions with no monetary reward (Knowledge, Swag, Kudos) to isolate linguistic effects.  

2. <b>NLP Feature Engineering</b>  
   - Extracted multiple linguistic features, including:  
     - Readability metrics (Flesch-Kincaid, SMOG, Gunning Fog).  
     - Semantic complexity (language model surprisal, embedding jumps).  
     - Technical jargon density (low-frequency token ratios).  
     - Emotional tone (anger, joy, sadness, surprise via Hugging Face models).  
     - Syntactic and rhetorical patterns (parse tree depth, cue calls, passive voice, calls-to-action).  

3. <b>Modelling</b>  
   - Applied Lasso regressions to control multicollinearity.  
   - Tree-based models (Random Forest, Gradient Boosting) to capture nonlinear effects and feature importances.  
   - Classification models for engagement tiers, validated with precision, recall, and F1-score.  
   - Unsupervised clustering with HDBSCAN + UMAP to reveal archetypal competition designs.  

4. <b>Validation</b>  
   - Cross-validation and shuffled target tests to ensure robustness.  
   - SHAP values used to interpret directional feature effects.  

5. <b>Recommendations</b>  
   - Guidance for both competition organisers and Kaggle platform operators, including templates that encourage effective linguistic framing.  


<h2>Findings</h2>

- **Key linguistic drivers of participation:**  
  - High cue call density (e.g., “Submit”, “Use”, “Combine”) strongly boosted engagement.  
  - Deeper syntactic structures (longer parse trees, embedded reasoning) improved comprehension and participation.  
  - Lower jargon density increased accessibility across solver backgrounds.  
  - Positive emotional tone (joy) correlated with significantly higher participation.  

- **Quantified Impact (Regression Results):**  
  - Each additional cue call → ≈ +101 participants.  
  - Higher cue call density → ≈ +582 participants.  
  - Joyful tone → ≈ +398 participants.  
  - Deeper parse trees → ≈ +31 participants.  

- **Clustering Insights:**  
  - Identified a “high-participation archetype” cluster with ≈20× more participants than others, characterised by frequent cue calls, detailed reasoning, and positive tone.  

- **Strategic Implications:**  
  - Competition organisers should craft overviews with consistent calls-to-action, a positive tone, and accessible language.  
  - Platform operators could standardise templates that prompt for these features, while discouraging overly negative or jargon-heavy language.  
