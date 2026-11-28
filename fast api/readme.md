````python
os.makedirs("trained_models", exist_ok=True)

app.mount("/reports",StaticFiles(directory="reports"), name="reports")

@app.post("/upload")
async def upload(target: str=Form(...), file: UploadFile = File(...)):
    df=pd.read_csv(file.file)
    models=select_model(df,target)
````
