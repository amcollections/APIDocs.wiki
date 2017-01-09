The /id/media endpoint is used to obtain media (images and pdf documents) that’s associated with subjects.

In this example, we’re looking for the image whose URI is http://api.aucklandmuseum.com/id/media/v/232518. 
This URI is fully resolvable and by default, will return the original image.

The API provides the same image in multiple sizes, depending on the query parameter rendering.

The following table summarises the renderings available for the various media rdf:type’s.

|rdf:type|rendering|note|
|---|---|---|
|ecrm:E38_Image|	original.jpg|	The original jpeg  |
|ecrm:E38_Image|	thumbnail.jpg|	jpeg image with a fixed width of 70px  |
|ecrm:E38_Image|	preview.jpg|	jpeg image with a fixed height of 100px  |
|ecrm:E38_Image|	standard.jpg|	jpeg image with a fixed with of 440px and a fixed height of 440px  |
|ecrm:E31_Document|	original.pdf|	The original PDF  |
|ecrm:E31_Document|	original.jpg|	JPEG of the first page of the PDF  |

Getting the image with the URI and a rendering is simple. Just use the URI along with an appropriate value for the query parameter rendering and an appropriate Accept header:

http://api.aucklandmuseum.com/id/media/v/232518?rendering=original.jpg

The response is the thumbnail version of the original image with content type image/jpeg.