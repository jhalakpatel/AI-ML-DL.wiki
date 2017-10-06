# Generative Adversarial Networks Basics
Generative models can be used to convert 2D images into 3D images. 
GANs are normally used on top of Generative models. (GANs is not different way of creating Generative Model)

The gist of GAN's:
1. Generative model output + actual output --> learn a discriminator --> predict 0 or 1
2. Train the discriminator to predict 0 or 1 i.e. discriminate between good or bad images, real or fake images
3. Train the generator to defeat the discriminator - thus generating images which are like real
4. Repeat, retraining the discriminator to discriminate between real and looking like real but fake images.
5. Again retraining the generator.

Thus, the NN will be able to create new images, (similar to real images) with adversarial discriminator.

Problems while training GANs: Mode Collapse i.e. when generator and discriminator have reached a stalemate.

1. [Pixel Art Using GANs](https://medium.com/@ageitgey/abusing-generative-adversarial-networks-to-make-8-bit-pixel-art-e45d9b96cee7)

