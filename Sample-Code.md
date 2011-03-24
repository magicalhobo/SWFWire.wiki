## Parse a SWF and view the result:
```as3
public function parse(bytes:ByteArray):void
{
    var reader:AsyncSWFReader = new AsyncSWFReader();
 
    reader.addEventListener(AsyncSWFReaderEvent.TAG_READ, tagReadHandler);
    reader.addEventListener(AsyncSWFReaderEvent.READ_COMPLETE, completeHandler);
 
    reader.read(new SWFByteArray(bytes));
}
 
private function tagReadHandler(ev:AsyncSWFReaderEvent):void
{
    var current:uint = ev.context.bytes.getBytePosition();
    var max:uint = ev.context.bytes.getLength();
    trace('Read '+current+' bytes out of '+max);
}
 
private function completeHandler(ev:AsyncSWFReaderEvent):void
{
    Debug.dump(ev.result.swf);
}
```
This example uses the AsyncSWFReader so that each tag is read separately. This way the UI remains responsive, since parsing Flex-based swfs may take a couple seconds. 