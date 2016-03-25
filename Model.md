
``` javascript
var DeviceSchema = new Schema({
  name: String,
  user: {type: mongoose.Schema.ObjectId,ref: 'User'},
  model: String,
  uuid: String
});

var RecipeSchema = new Schema({
  user: {type: mongoose.Schema.ObjectId,ref: 'User'},
  device: {type: mongoose.Schema.ObjectId,ref: 'Device'},
  action: {type: String, enum: ["on", "off", "toggle"] },
  Date: String,
  Usage: {
    device: {type: mongoose.Schema.ObjectId,ref: 'Device'},
    minute: Number,
    calc: {type:String, enum: ["sum", "average"]},
    condition: {type:String, enum: ["under", "over"]},
    value: Number
  }
});
```