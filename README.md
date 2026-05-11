# Backend

### nuget consolba
```cs
Add-Migration InitialCreate
Update-Database
```
### models
```cs
  // Series.cs
public class Series
{
    public int Id { get; set; }
    public string Title { get; set; }
    public string Genre { get; set; }
    public int ReleaseYear { get; set; }
    public List<Episode> Episodes { get; set; } = new();
}

// Episode.cs
public class Episode
{
    public int Id { get; set; }
    public string Title { get; set; }
    public int Duration { get; set; }
    public int EpisodeNumber { get; set; }
    public int SeriesId { get; set; }
    public Series Series { get; set; }
}
```

### dtok
```cs
  // SeriesDto.cs
public class SeriesDto
{
    public int Id { get; set; }
    public string Title { get; set; }
    public string Genre { get; set; }
    public int ReleaseYear { get; set; }
    public List<EpisodeDto> Episodes { get; set; } = new();
}

// EpisodeDto.cs
public class EpisodeDto
{
    public int Id { get; set; }
    public string Title { get; set; }
    public int Duration { get; set; }
    public int EpisodeNumber { get; set; }
}
```

### dbcontext
```cs
  public class AppDbContext : DbContext
{
    public AppDbContext(DbContextOptions<AppDbContext> options) : base(options) { }
    public DbSet<Series> Series { get; set; }
    public DbSet<Episode> Episodes { get; set; }
    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        modelBuilder.Entity<Episode>()
            .HasOne(e => e.Series)
            .WithMany(s => s.Episodes)
            .HasForeignKey(e => e.SeriesId)
            .OnDelete(DeleteBehavior.Cascade); // törléskor epizódok is törlődnek
    }
}
```

### methodusok
```cs

[Route("api/[controller]")]
[ApiController]
public class SeriesController : ControllerBase
{
    private readonly AppDbContext _context;
  
    public SeriesController(AppDbContext context)
    {
        _context = context;
    }

    // GET: api/Series
    [HttpGet]
    public async Task<ActionResult<IEnumerable<SeriesDto>>> GetSeries()
    {
        return await _context.Series
            .Include(s => s.Episodes)
            .Select(s => new SeriesDto
            {
                Id = s.Id,
                Title = s.Title,
                Genre = s.Genre,
                ReleaseYear = s.ReleaseYear,
                Episodes = s.Episodes.Select(e => new EpisodeDto
                {
                    Id = e.Id,
                    Title = e.Title,
                    Duration = e.Duration,
                    EpisodeNumber = e.EpisodeNumber
                }).ToList()
            })
            .ToListAsync();
    }

    // GET: api/Series/5
    [HttpGet("{id}")]
    public async Task<ActionResult<SeriesDto>> GetSeries(int id)
    {
        var series = await _context.Series
            .Include(s => s.Episodes)
            .FirstOrDefaultAsync(s => s.Id == id);

        if (series == null) return NotFound();

        return new SeriesDto
        {
            Id = series.Id,
            Title = series.Title,
            Genre = series.Genre,
            ReleaseYear = series.ReleaseYear,
            Episodes = series.Episodes.Select(e => new EpisodeDto
            {
                Id = e.Id,
                Title = e.Title,
                Duration = e.Duration,
                EpisodeNumber = e.EpisodeNumber
            }).ToList()
        };
    }

    // POST: api/Series
    [HttpPost]
    public async Task<ActionResult<SeriesDto>> PostSeries(SeriesDto dto)
    {
        var series = new Series
        {
            Title = dto.Title,
            Genre = dto.Genre,
            ReleaseYear = dto.ReleaseYear,
            Episodes = dto.Episodes.Select(e => new Episode
            {
                Title = e.Title,
                Duration = e.Duration,
                EpisodeNumber = e.EpisodeNumber
            }).ToList()
        };

        _context.Series.Add(series);
        await _context.SaveChangesAsync();

        dto.Id = series.Id;
        return CreatedAtAction(nameof(GetSeries), new { id = series.Id }, dto);
    }

    // PUT: api/Series/5
    [HttpPut("{id}")]
    public async Task<IActionResult> PutSeries(int id, SeriesDto dto)
    {
        var series = await _context.Series
            .Include(s => s.Episodes)
            .FirstOrDefaultAsync(s => s.Id == id);

        if (series == null) return NotFound();

        series.Title = dto.Title;
        series.Genre = dto.Genre;
        series.ReleaseYear = dto.ReleaseYear;

        // Meglévő epizódok frissítése / új hozzáadása
        foreach (var episodeDto in dto.Episodes)
        {
            var existing = series.Episodes.FirstOrDefault(e => e.Id == episodeDto.Id);
            if (existing != null)
            {
                existing.Title = episodeDto.Title;
                existing.Duration = episodeDto.Duration;
                existing.EpisodeNumber = episodeDto.EpisodeNumber;
            }
            else
            {
                series.Episodes.Add(new Episode
                {
                    Title = episodeDto.Title,
                    Duration = episodeDto.Duration,
                    EpisodeNumber = episodeDto.EpisodeNumber
                });
            }
        }

        // Törölt epizódok eltávolítása
        series.Episodes.RemoveAll(e => !dto.Episodes.Any(de => de.Id == e.Id));

        await _context.SaveChangesAsync();
        return NoContent();
    }

    // DELETE: api/Series/5
    [HttpDelete("{id}")]
    public async Task<IActionResult> DeleteSeries(int id)
    {
        var series = await _context.Series
            .Include(s => s.Episodes)
            .FirstOrDefaultAsync(s => s.Id == id);

        if (series == null) return NotFound();

        // Cascade Delete miatt ez automatikus, de explicit is megtehetjük
        _context.Episodes.RemoveRange(series.Episodes);
        _context.Series.Remove(series);
        await _context.SaveChangesAsync();

        return NoContent();
    }
}
```
