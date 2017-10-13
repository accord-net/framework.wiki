i am using `VideoFileWrite `in my code and produce an avi file by it and write video frames with `WriteVideoFrame `method. when i use WriteVideoFrame(Bitmap,RimeSpan) overload it raise this exception

![VideoException: Error wile encoding video frame](https://pasteboard.co/GOLHEYT.png)

i am using a backgroundWorker. this is my code



`private void Bkw_DoWork(object sender, DoWorkEventArgs e)`
        `{    try`
                `{`
                `vfile.Open("test.avi", (int)SystemParameters.PrimaryScreenWidth, (int)SystemParameters.PrimaryScreenHeight, 15, VideoCodec.MPEG4, 3000000);`
                `while (isRecording) {`
                
                    `{`
                        `var ctimeticks = DateTime.Now.Ticks;`
                        `var bmp = CaptureScreen.CaptureDesktopWithCursor();`

                        `vfile.WriteVideoFrame(bmp,TimeSpan.FromTicks(ctimeticks-recStartTime));`
                        `bmp.Dispose();`
                    `}`
                   
                        


                `}`

            `}`
                `catch (Exception x)`
                `{`
                    `MessageBox.Show(x.ToString());`
                `}`
        `}`
