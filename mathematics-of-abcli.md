A significant fraction of contemporary machine learning is executed in a combination of python and bash. In this model, python cli's are called in a sequence. Each call consumes one or more objects and creates/modifies one or more objects. Each call also receives control args. Here is a formalization for a python call,

```python
python app_name task \
    --input_1 <input-object-1> \
    ... \
    --input_i <input-object-i> \
    --output_1 <output-object-1> \
    ... \
    --output_j <output-object-j> \
    --arg_1 <value-1> \
    ... \
    --arg_k <value-k>
```

- [[objects]] 🔥 
- [[args]] 🔥 

https://github.com/kamangir/giza

🔥 

---

using https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/writing-mathematical-expressions