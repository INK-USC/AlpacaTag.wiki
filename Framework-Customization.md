## Model Customization

You can build your own model stacking the modules in the project.

### Where is the model and modules?
```bash
AlpacaTag:
  - alpaca_client
  + alpaca_server:
      + pytorchAPI
          - active_learning
          + models:
              - cnn_bilstm_crf.py
              - cnn_cnn_crf.py
                ...
          - modules:
              - baseRNN.py
              - CharEncoderCNN.py
              - DecoderCRF.py
                ...
  - annotation
```

Using the modules we have, build your own model by simple stacking the modules. Then, put your model into models folder.

### How can I change the model to my customized model?

wrapper.py
```bash
self.model = CNN_BiLSTM_CRF(self.p.word_vocab_size,
                                    self.word_embedding_dim,
                                    self.word_lstm_size,
                                    self.p.char_vocab_size,
                                    self.char_embedding_dim,
                                    self.char_lstm_size,
                                    self.p._label_vocab.vocab, pretrained=embeddings)
```
change the name of model class into your model's name. 
```bash
self.model = CUSTOMIZED_MODEL(self.p.word_vocab_size,
                                    self.word_embedding_dim,
                                    self.word_lstm_size,
                                    self.p.char_vocab_size,
                                    self.char_embedding_dim,
                                    self.char_lstm_size,
                                    self.p._label_vocab.vocab, pretrained=embeddings)
```

## Active learning Customization

### Where is the active learning methods?
```bash
AlpacaTag:
  - alpaca_client
  + alpaca_server:
      + pytorchAPI
          + active_learning:
              - acquisition.py
          - models
          - modules
  - annotation
```