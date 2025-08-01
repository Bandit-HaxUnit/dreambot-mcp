# org.dreambot.api.methods.Randoms

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/api/methods/Randoms.html)

Checks if the given {@param target} is less than or equal to a random value between 0(inclusive) and 100 (exclusive)


## Methods

- `static boolean chance ​(int target)()` — Checks if the given {@param target} is less than or equal to a random value between 0(inclusive) and 100 (exclusive)
- `static boolean chance ​(int target,
      int overall)()` — Checks if the given {@param target} is less than or equal to a random value between 0(inclusive) and {@param overall}(exclusive)
 Method just returns Calculations.random(overall) <= target
- `static java.util.Random getSecureRandom()` — 
- `static double getSeededDouble ​(java.lang.String seed,
               double min,
               double max)()` — 
- `static int getSeededInt ​(java.lang.String seed,
            int min,
            int max)()` — 
- `static double nextGammaRandom ​(int shape,
               int scale)()` — Generates a random value from the GammaDistribution
- `static double nextGaussianRandom ​(double mean,
                  double sigma)()` — Generates a random value from the Normal (or Gaussian) distribution with specified mean and standard deviation.
- `static double nextHypergeometricRandom ​(int populationSize,
                        int numberOfSuccesses,
                        int sampleSize)()` — Generates a random value from the HypergeometricDistribution .
- `static double nextLogNormalDistributionRandom ​(double scale,
                               double shape)()` — Generates a lognormal distribution using the provided parameters with an inverse absolute accuracy of 1e-9 and
 uses a Well19937c number generator to return a sample
- `static double random ​(double lower,
      double upper)()` — Generates a uniformly distributed random value from the open interval (lower, upper) (i.e., endpoints excluded).
- `static int random ​(int high)()` — Returns a number between 0 (inclusive) and high (exclusive)
- `static int random ​(int min,
      int max)()` — Gets a random number between min (inclusive) and max (exclusive)
- `static long random ​(long min,
      long max)()` — Gets a random number between min (inclusive) and max (exclusive)
- `static void setSeed ​(long seed)()` — 
- `static void setSeed ​(java.lang.String salt)()` — 
