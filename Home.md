 <?php
            $n=1;   // количество выводимых записей
            $recent = new WP_Query("cat=39,-25&showposts=$n");
            while($recent->have_posts()) : $recent->the_post();
            ?>
                            
                    <a href="<?php echo get_permalink();?>"><?php the_title(); ?></a>
               
              
                    <?php the_post_thumbnail('large'); ?>
                
                
                    <?php the_excerpt(); ?>
               

     
            <?php endwhile; ?>
