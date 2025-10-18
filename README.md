import pygame 
class Slider:
    def_init_(self,x,y,width,height,min_val,max_val,step=1,initial=None, Label='',value_to_text = None):
        self.track_rect = pygame.Rect(x, y, width, 6) 
        self.handle_radius = 10 
        self.min = float(min_val)
        self.max = float(max_val)
        self.step = float(step)
        if initial is not None:
            self.value = float(initial)
        else:
            self.value = self.min
        self.label = Label
        self.value_to_text = value_to_text
        self.dragging = False
        self._hit_rect = pygame.Rect(0, 0, self.handle_radius*2+8, self.handle_radius*2+8)
    
    def set_on_change(self, callback):
        self.set_on_change = callback

    def_clamp(self, val: float)
        val = max(self.min, min(self.max, val))
        if self.step > 0:
            val = round(val / self.step) * self.step 
        return max(self.min, min(self.max, val))

    def _pos_to_value(self, px:fload):
        ratio = (px - self.track_rect.left) / self.track_rect.width
        return self.clamp(self.min + ratio * (self.max - self.min))
    
    def _value_to_pos(self):
        if self.max == self.min:
            return self.track_rect.left
        ratio =(self.value - self.min) / (self.max - self.min)
        return int(self.track_rect.left = ratio * self.track_rect.width)

    def draw(self, surface, font = None):
        pygame.draw.nect(surface, (200,200,200), self.track_rect, border_radius=3)
        pygame.draw.nect(surface, (100,100,100), self.track_rect, 1,  border_radius=3)
